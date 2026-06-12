# Research: sources/linux/drivers/platform/x86/intel/Makefile

## Purpose
This Makefile maps Intel platform-x86 Kconfig symbols to build subdirectories and module objects. It centralizes Intel driver naming by wrapping many leaf objects in `intel-<target>.o` modules.

## Important APIs/Data Structures
The file uses kbuild variables such as `obj-$(CONFIG_...)`, grouped `intel-target-$(CONFIG_...)`, and the `INTEL_OBJ_TARGET` `define`. Subdirectories include `atomisp2/`, `ifs/`, `int1092/`, `int3472/`, `pmc/`, `pmt/`, `speed_select_if/`, `telemetry/`, `wmi/`, and `uncore-frequency/`.

## Control Flow
Kbuild first descends into enabled subdirectories. It then accumulates enabled leaf driver object names into `intel-target-y` or `intel-target-m`. The two `foreach` expansions strip suffixes and emit per-driver wrapper rules, for example creating `intel-hid.o` from `hid.o`.

## Dependencies
The Makefile depends on Kconfig symbols defined in the sibling `Kconfig` and sourced sub-Kconfigs. It also assumes kbuild support for generated variable names and object aggregation.

## Integration Points
This file is the build bridge for C files in the current directory, including `hid.c`, `ehl_pse_io.c`, `int0002_vgpio.c`, `ishtp_eclite.c`, `bytcrc_pwrsrc.c`, `bxtwc_tmu.c`, `chtdc_ti_pwrbtn.c`, `chtwc_int33fe.c`, `crystal_cove_charger.c`, `mrfld_pwrbtn.c`, and `plr_tpmi.c`.

## Risks
The wrapper pattern means object and module naming are coupled; a mismatch between a source basename and expected module name breaks build output. Adding a driver to Kconfig without adding it to the proper `intel-target-*` or `obj-*` line leaves it unbuilt.

## Test/Build Signals
Signals include `make drivers/platform/x86/intel/` producing expected `intel-*.ko` modules or built-ins, and all referenced object basenames resolving to source files or subdirectory Makefiles.
