# Research: sources/linux/tools/memory-model/linux-kernel.cfg

## Purpose
Configures herd7/LKMM visualization and model execution defaults for Linux-kernel memory-model litmus tests.

## Important APIs/Data Structures
The file points to `linux-kernel.def`, `linux-kernel.bell`, and `linux-kernel.cat`, selects `variant lkmmv2`, and sets graph/display attributes such as columns, squishing, event visibility, scaling, fonts, splines, padding, and edge colors.

## Control Flow
There is no procedural flow. The memory-model tools read directives in order to load macros/model files and configure generated graph output.

## Dependencies
Depends on sibling memory-model files `linux-kernel.def`, `linux-kernel.bell`, and `linux-kernel.cat`, plus herd7/LKMM tooling that understands these directives.

## Integration Points
Used when running LKMM litmus tests so the same macro definitions and graph conventions apply across tests.

## Risks
Incorrect relative filenames break model loading. Display settings can hide useful information, such as register events or initial/final reads, during debugging even though they make standard output cleaner.

## Test/Build Signals
Signal is successful herd7 invocation using this config and expected graph styling for generated outputs.
