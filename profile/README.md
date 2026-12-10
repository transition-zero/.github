<a href="https://www.transitionzero.org/">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://github.com/transition-zero/.github/raw/main/profile/img/transitionzero-logo-dark.png">
    <img alt="TransitionZero logo" width="400px" src="https://github.com/transition-zero/.github/raw/main/profile/img/transitionzero-logo-light.png">
  </picture>
</a>

# TransitionZero

TransitionZero is a climate tech non-profit founded in 2021. Our mission is to create the global standard for power system modelling. Our software is proven, open, and built for the AI era.

## Conductor

A free, fully open source desktop app for building, running, and analysing power system models on your own machine. Edit models in spreadsheet-style tables, keep every version, branch to test scenarios, and inspect results in place. It's built to be framework-agnostic, starting with PyPSA. It works fully offline and includes an MCP server, so AI assistants can work with your models.

One-click installers for Windows, macOS (Apple silicon), and Linux are on the [releases page](https://github.com/transition-zero/tz-ps-conductor/releases). See the [repo](https://github.com/transition-zero/tz-ps-conductor), [wiki](https://github.com/transition-zero/tz-ps-conductor/wiki), and [Conductor page](https://www.transitionzero.org/products/conductor).

## TZ-HiGHS

Our prototype open source fork of the [HiGHS](https://github.com/ERGO-Code/HiGHS) solver, tuned for energy models and built into Conductor. Its interior-point method is up to 16x faster than the latest HiGHS release on public energy models from the Open Energy Benchmark, though results vary by model. It's a drop-in replacement for `highspy`. See the [repo](https://github.com/transition-zero/TZ-HiGHS).

## Scenario Builder

[Scenario Builder](https://builder.transitionzero.org), our open access cloud platform built on Conductor, lets policymakers, planners and investors build, analyse and share power system models in the browser: capacity expansion and hourly dispatch in a single workflow, solved in the cloud.

It runs on TZ-OSeMOSYS for long-term capacity expansion and the community-built [PyPSA](https://github.com/pypsa/pypsa) for hourly dispatch. AMP, the AI modelling agent built into the platform, helps build scenarios, debug infeasible runs and analyse results in plain language. All of it is supported by model-ready data for 163 countries, solutions engineering and [market insights](https://www.transitionzero.org/insights).

## TZ-OSeMOSYS

`pip install tz-osemosys`

Our rebuilt, tested implementation of OSeMOSYS for long-term capacity expansion. Define a model in YAML or Python, solve it with HiGHS, CBC, Gurobi or CPLEX, and inspect every equation. Backwards-compatible with existing OSeMOSYS and otoole workflows. See the [repo](https://github.com/transition-zero/tz-osemosys) and [docs](https://docs.transitionzero.org).

## Get involved

Try Conductor and TZ-HiGHS, raise an [issue](https://github.com/transition-zero/tz-ps-conductor/issues), and tell us what you'd like to see next. Your feedback shapes the roadmap. For Conductor, TZ-HiGHS and Scenario Builder updates and new releases, sign up to our [newsletter](https://www.transitionzero.org/newsletter).

## Join us!

See our [careers page](https://www.transitionzero.org/careers) for open roles.
