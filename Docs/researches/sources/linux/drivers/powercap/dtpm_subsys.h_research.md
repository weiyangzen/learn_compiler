# Research: sources/linux/drivers/powercap/dtpm_subsys.h

## Purpose
This internal header declares DTPM backend operation objects and builds the static backend list used by the DTPM core.

## Important APIs and Data Structures
- `extern struct dtpm_subsys_ops dtpm_cpu_ops;`
- `extern struct dtpm_subsys_ops dtpm_devfreq_ops;`
- `struct dtpm_subsys_ops *dtpm_subsys[]` conditionally contains pointers to CPU and devfreq backends based on Kconfig.

## Control Flow
The header itself has no runtime flow. When included by `dtpm.c`, preprocessor conditions populate `dtpm_subsys[]`. The DTPM core then iterates this array for backend setup, init, and exit.

## Dependencies
It depends on `struct dtpm_subsys_ops` being defined before inclusion, normally through `linux/dtpm.h` included by `dtpm.c`. It also depends on `CONFIG_DTPM_CPU` and `CONFIG_DTPM_DEVFREQ`.

## Integration Points
This header is the compile-time integration point between the DTPM core and optional backend files `dtpm_cpu.c` and `dtpm_devfreq.c`.

## Risks
The header defines a non-static array in the including translation unit, so it should remain included in only one C file. Adding a backend requires both an extern declaration and a conditional entry. If a backend symbol is enabled in Kconfig but not linked by the Makefile, this array will expose link errors.

## Test and Build Signals
Build matrix checks should compile DTPM with no backends, CPU-only, devfreq-only, and both backends. Link success confirms the conditional externs and Makefile entries agree.
