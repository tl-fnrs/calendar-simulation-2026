# Contribution calendar simulation · September–October 2026

This repository contains **319 fictional commits** across 51 days. The dates were generated retrospectively to illustrate how a calendar visualizes different activity levels. They do not represent work performed on those dates.

Each sample changes only `SIMULATION.txt` and uses the fictional identity `Calendar Demo <demo@example.invalid>`. The final documentation commit adds this explanation and the calendar.

## View the calendar

Download [calendar.html](calendar.html) and open it locally in a browser. Hover over a date to see its sample count. The file is self-contained and uses no scripts or external services.

## Check the data

Run the following command in a clone to count the samples by date.

```sh
git log --format=%as -- SIMULATION.txt | sort | uniq -c
```
