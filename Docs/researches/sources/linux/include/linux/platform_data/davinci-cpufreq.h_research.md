# Research: sources/linux/include/linux/platform_data/davinci-cpufreq.h

## Purpose
This header defines TI DaVinci CPU frequency platform support. It lets DaVinci board/platform code provide frequency tables and voltage/setup hooks to the CPUFreq driver.

## Important APIs/data structures
- `struct davinci_cpufreq_config` contains a `cpufreq_frequency_table`, a `set_voltage(index)` hook, and an `init()` hook.
- `davinci_cpufreq_init()` is declared when `CONFIG_CPU_FREQ` is enabled and becomes a no-op inline returning zero otherwise.

## Control flow
Platform code supplies a frequency table and optional initialization/voltage callbacks. During CPUFreq initialization, the driver consumes the table, calls platform setup as needed, and invokes `set_voltage` when changing operating points.

## Dependencies
The header includes `<linux/cpufreq.h>` for frequency-table definitions and gates the init function on `CONFIG_CPU_FREQ`.

## Integration points
DaVinci machine setup and the CPUFreq driver meet at `struct davinci_cpufreq_config`. Voltage scaling is delegated to board-specific code through the callback rather than encoded in the generic driver.

## Risks
Frequency-table indices and voltage callback indices must stay aligned. Returning success from the no-op `davinci_cpufreq_init()` when CPUFreq is disabled means callers cannot use it to prove runtime frequency scaling exists.

## Test/build signals
Build both CPUFreq-enabled and disabled configurations. Runtime signals include a registered CPUFreq policy, valid frequency table entries, and successful voltage changes around frequency transitions.
