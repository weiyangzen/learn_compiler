# Research: sources/linux/drivers/pps/generators/Kconfig

## Purpose
This file defines configuration for the PPS generator subsystem and its generator drivers.

## Important APIs/Data Structures
The main symbol is `PPS_GENERATOR`, a tristate that builds the generator core as `pps_gen_core.ko` when modular. Child symbols are `PPS_GENERATOR_DUMMY` for a debug generator and `PPS_GENERATOR_TIO` for Intel Time-Aware IO PPS generation.

## Control Flow
When `PPS_GENERATOR` is enabled, the menu exposes the dummy generator and the Intel TIO generator. `PPS_GENERATOR_TIO` depends on `X86 && CPU_SUP_INTEL`, reflecting its reliance on Intel ART/TSC features and Intel PMC TIO hardware.

## Dependencies
This Kconfig fragment depends on the parent PPS menu including it and on architecture/CPU support for the TIO option. The generator core and drivers depend on PPS generator kernel APIs provided by headers outside this file.

## Integration Points
Selected symbols drive `drivers/pps/generators/Makefile`. The generator core exposes `/dev/pps-genN` devices and class sysfs attributes, while concrete generator drivers register through `pps_gen_register_source()`.

## Risks
The dummy generator generates no physical PPS signal and is only for testing missed-pulse notification paths. TIO support requires specialized hardware outside Linux to observe the generated pulses, so enabling it without matching platform hardware is not useful.

## Test/Build Signals
Build signals are `pps_gen_core.ko`, optional `pps_gen-dummy`, and optional `pps_gen_tio`. Configuration should hide TIO on non-Intel or non-x86 builds.
