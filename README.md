# Material for the TDB seminar "Fast and flexible numerical solutions for hyperbolic PDEs in Julia with Trixi.jl" in Uppsala

[![License: MIT](https://img.shields.io/badge/License-MIT-success.svg)](https://opensource.org/licenses/MIT)

This repository contains some material introducing the programming language
[Julia](https://julialang.org) and the Julia package
[Trixi.jl](https://github.com/trixi-framework/Trixi.jl), providing adaptive
numerical methods for conservation laws in Julia.

## Abstract

Trixi.jl is a numerical simulation framework for adaptive, high-order discretizations of conservation laws written in Julia. It has a modular architecture that allows users to easily extend its functionality and was designed to be useful to experienced researchers and new users and students alike. In this talk, we will provide a brief introduction to the Julia programming language. After this, we will demonstrate what you can do with Trixi.jl and discuss how one could use it (and extend it) for one's own research. Trixi.jl puts an emphasis on having a fast implementation via multi-threading, MPI or (experimental) GPU parallelization, and integrates well with other packages of the Julia ecosystem, such as OrdinaryDiffEq.jl for time integration, ForwardDiff.jl for automatic differentiation, or Plots.jl for visualization.

## Installing Julia

To obtain Julia, go to https://julialang.org/downloads/ and download
Julia v1.11. The notebooks were developed with Julia v1.11.3.
We recommend using juliaup as described on the website, which lets you
install this version with `juliaup add 1.11`.

## Introduction to Julia

The material for the brief introduction to Julia is contained in the directory
`introduction_to_julia` in this repository. It is written as a
[Pluto.jl](https://github.com/fonsp/Pluto.jl) notebook that can be updated
interactively. You can also see a
[static preview online](https://trixi-framework.github.io/talk-2026-uppsala-julia-trixi/Introduction_to_Julia.html).

## Introduction to Trixi.jl

The material for the brief introduction to Trixi.jl is contained in the directory
`introduction_to_trixi` in this repository. It covers a basic setup, AMR on curved meshes,
and classic vs. upwind SBP operators (via [SummationByPartsOperators.jl](https://github.com/ranocha/SummationByPartsOperators.jl))
It is written as a [Pluto.jl](https://github.com/fonsp/Pluto.jl) notebook that can be updated
interactively. You can also see a
[static preview online](https://trixi-framework.github.io/talk-2026-uppsala-julia-trixi/Introduction_to_Trixi.html).

## Authors

This repository was created by [Andrew Winters](https://liu.se/en/employee/andwi94).
It is inspired by and partially derived from the tutorials

- Hendrik Ranocha and Michael Schlottke-Lakemper (2023), [Trixi.jl: Adaptive high-order numerical simulations of hyperbolic PDEs in Julia](https://github.com/trixi-framework/tutorial-2023-kassel)
- Hendrik Ranocha, Marco Artiano, and Arpit Babbar (2025), [A brief introduction to Julia and Trixi.jl](https://github.com/trixi-framework/talk-2025-Julia_and_Trixi_in_Frankfurt)

## License

The contents of this repository are licensed under the MIT license (see [LICENSE.md](LICENSE.md)).