# Hi, I'm Talha Uçar

I'm an Actuarial Science student in Türkiye. I use statistics and programming to study risk and uncertainty. One question I like to ask is how much a prediction improves when I add a more complex model.

![Python](https://img.shields.io/badge/Python-306998?style=flat-square&logo=python&logoColor=white)
![R](https://img.shields.io/badge/R-276DC3?style=flat-square&logo=r&logoColor=white)
![Excel](https://img.shields.io/badge/Excel-217346?style=flat-square)
![pandas](https://img.shields.io/badge/pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-155F70?style=flat-square&logo=scikitlearn&logoColor=white)

## [CineScope](https://github.com/tallaucar/CineScope) · Choosing a TV series

Would you pick a show with a higher average rating or one that stays consistent across seasons? I built CineScope so viewers can decide how much that trade-off matters to them.

**[Try the app](https://cinescope-talha-ucar.linenokapi256.chatgpt.site/)** · [Explore the notebook](https://github.com/tallaucar/CineScope/blob/main/CineScope_IMDb.ipynb) · [View the slides in Turkish](https://github.com/tallaucar/CineScope/blob/main/CineScope_Presentation.pdf)

I analyzed 2,265 season records from 876 shows in a 1990–2018 IMDb archive. For the 277 shows with ratings for all three opening seasons, I compared three ways to predict the third season.

| Method | Mean absolute error in IMDb points |
| --- | ---: |
| Reuse the second-season rating | **0.2248** |
| Linear regression | 0.2350 |
| Random forest | 0.2682 |

The simplest method had the lowest error. Predicting whether ratings would drop was harder. Logistic regression got 139 cases right, while always predicting no drop got 140 right. I left that classifier out of the recommendation system.

**Try it yourself.** In the app's default mystery selection, move the stability slider from 1 to 0. Watch which show takes second place.

## GitHub activity

[Repositories](https://github.com/tallaucar?tab=repositories) · [CineScope commit history](https://github.com/tallaucar/CineScope/commits/main/)
