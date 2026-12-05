# Who goes back to prison in New York, and why?
*Tai Chou-Kudu · December 2026 · [LinkedIn](https://www.linkedin.com/in/taiChou) · [GitHub](https://www.github.com/tai-chou-kudu)*

I'm interested in the work that [Recidiviz](https://www.recidiviz.org) does with state corrections agencies, where they use the agencies' own data to help criminal justice leaders make decisions that reduce incarceration and improve outcomes. For this project, I will use public data from New York to look at one driver of incarceration: returns to prison for parole violations. I have worked with criminal justice data before, as a Bluebonnet Data fellow with La Defensa, where I built an arrest map and crime trend tools for a decriminalization campaign in Los Angeles County.

The data for this project comes from the New York State Department of Corrections and Community Supervision (DOCCS), and shows returns to prison within 3 years of release and the people on parole each year. DOCCS records two types of returns: returns for a new felony offense and returns for a technical violation of parole. I will compare the two types by year of release and by age.

## Most returns were for parole violations
Of about 299,000 releases from 2008 to 2021, 37% ended in a return to prison within 3 years. About 77% of those returns were for a parole violation.

![Releases and returns by year](figures/chart4_return_counts.png)

The number of releases also went down over this time, from 26,867 in 2008 to 11,940 in 2021. For people released in 2008, about 8,000 returned for a parole violation. For people released in 2021, it was about 1,000.

## Parole violation returns decreased after 2015

![Returns by reason and year of release](figures/chart1_returns_by_reason.png)

From 2008 to 2015, 30% to 34% of releases each year ended in a return for a parole violation. This rate decreased to 8% for people released in 2021. The new felony return rate stayed between about 5% and 10% in every year. In 2021, the new felony return rate (10%) was higher than the parole violation return rate (8%).

The 3-year follow-up for releases from 2019 to 2021 overlaps with COVID-19, when DOCCS paused intake for several months, and with the Less Is More Act, which changed parole violation rules in March 2022. The DOCCS report on 2021 releases says that the pause in intake may be part of the reason for the decrease. This data cannot separate these causes.

## Fewer people have been on parole since 2022

![People on parole each March](figures/chart5_parole_population.png)

On March 31, 2008, 42,972 people were on parole in New York. From 2012 to 2020, the number stayed at about 36,000 to 37,000. It was about 34,800 in March 2021, then dropped to about 24,900 in March 2022 and about 18,700 in March 2023, and it was 17,414 in March 2026. The Less Is More Act took effect on March 1, 2022. It gives people on parole 30 days off their supervision for every 30 days without a violation, and DOCCS [announced](https://doccs.ny.gov/system/files/documents/2022/03/3.28.2022-lim-releases.pdf) that it would discharge about 8,000 people from parole under this rule by March 31, 2022.

## Return rates are lower for older people

![Returns by age at release](figures/chart2_returns_by_age.png)

About 48% of releases of people under 25 ended in a return, compared with 24% for people 55 to 64 and 13% for people 65 and older. With gender, year, and county held constant, each 10 years of age goes with about 14% lower odds of a parole violation return. This is consistent with the age-crime curve in criminology research.

## Age and supervision level

![Age 50+ on each supervision level](figures/chart3_supervision_age.png)

In March 2026, 29% of the 6,174 people on Level 1, the most intensive supervision level, were 50 or older. Level 3 had the lowest share of people 50 or older (17%). Supervision level is based on a COMPAS risk assessment and other criteria that are not in this data. I would like to know how people 50 and older are placed on Level 1, and how often they move to a lower level.

## Gender in this data
The gender column has two values, male and female. The data dictionary does not say if it records gender identity or the sex recorded at intake, so the data cannot show outcomes for transgender, nonbinary, or gender non-conforming people. Other sources show that their experience in prison is very different. In the 2011-12 National Inmate Survey, 39.9% of transgender people in state and federal prisons reported sexual victimization, compared with 4.0% of all people in state and federal prisons ([Bureau of Justice Statistics](https://bjs.ojp.gov/content/pub/pdf/svpjri1112_st.pdf)). In New York, the Sylvia Rivera Law Project and TakeRoot Justice collected 44 written surveys from trans, gender non-conforming, and intersex people in state prisons for their 2021 report ([It's Still War in Here](https://srlp.org/wp-content/uploads/2025/01/Its-Still-War-In-Here-1-2.pdf)). Gender identity data, collected in a way that protects data privacy, would make it possible to measure outcomes for this group.

## Other limits
- The release data has one row for each release, with only the year, county, gender, age, and return status. There are no person IDs or criminal histories, so it shows patterns for groups of people and can't show individual eligibility, for example for early discharge or a supervision level downgrade.
- DOCCS defines a parole violation return as a return for a technical violation, but the data does not say which rule was broken, for example a missed appointment or a missed curfew.
- The release data and the supervision data do not share an ID, so I could not follow a person from release to parole. I compared the two datasets side by side.

## Data and checks
- [Recidivism: Beginning 2008](https://data.ny.gov/d/y7pw-wrny) and [Parolees Under Community Supervision: Beginning 2008](https://data.ny.gov/d/pmxm-gftz), DOCCS, NY Open Data.
- I checked the release data against the counts in the DOCCS metadata, and compared my return rates with the DOCCS 3-year follow-up reports for [2016](https://doccs.ny.gov/system/files/documents/2022/10/2016-releases_three-year-post-release-follow-up-final-.pdf) and [2021](https://doccs.ny.gov/system/files/documents/2026/01/2021-releases_three-year-post-release-follow-up_final.pdf) releases. My count of 11,940 releases in 2021 is the same as the DOCCS report.

## Code
The analysis is in `recidiviz_ny_returns.ipynb`. It uses SQL (DuckDB, with an optional section that runs the by-year query in BigQuery) and Python (pandas, statsmodels, matplotlib). To run it, open it in Google Colab and click Runtime > Run all.
