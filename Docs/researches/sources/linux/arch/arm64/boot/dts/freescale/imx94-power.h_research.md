# Research: sources/linux/arch/arm64/boot/dts/freescale/imx94-power.h

## Purpose
This header defines numeric identifiers for i.MX94 power domains and performance domains used by ARM64 device-tree sources and related bindings. It is a pure binding catalog: the file gives stable symbolic names for power-managed hardware partitions such as `A55` cores, `DDR`, `DISPLAY`, `NETC`, and `WAKEUP`.

## Important APIs/data structures
The file has no functions or structs. Its interface is 31 preprocessor constants:

- `IMX94_PD_*` enumerates 19 power-domain IDs from `IMX94_PD_ANA` through `IMX94_PD_WAKEUP`.
- `IMX94_PERF_*` enumerates 11 performance-domain IDs from `IMX94_PERF_M33` through `IMX94_PERF_DISP`.

These constants act like ABI-facing enum values for DTS consumers.

## Control flow
There is no executable control flow. The only processing is C preprocessor inclusion:

- Header guard `__IMX94_POWER_H` prevents duplicate inclusion.
- DTS/C code that includes the header resolves symbolic power-domain names to integer literals during preprocessing.

## Dependencies
The file is self-contained:

- No `#include` directives.
- No macros derived from other headers.
- It depends only on external consumers interpreting the numeric values consistently.

## Integration points
Likely integration points within the DTS stack are:

- Device-tree source files that reference i.MX94 power domains in `power-domains` style properties.
- Firmware or SCMI-facing code paths that expect these domain indices.
- Drivers or binding documents that need shared symbolic names for the same numeric domain map.

The split between `PD` and `PERF` identifiers suggests separate integration with power gating and performance-scaling controls.

## Risks
- Numeric stability is critical. Reordering or renumbering would silently break any DTS or firmware contract that assumes these IDs.
- The file contains no inline documentation beyond symbol names, so consumers must infer semantic boundaries such as what `CCMSRCGPC` or `BBSM` covers.
- There is no compile-time validation that the values match firmware expectations.

## Test/build signals
- Build signal is minimal but strong: syntax errors would surface immediately when any DTS/C unit includes the header.
- There are no self-tests, assertions, or generated markers in the file.
- The most relevant validation signal is successful DT compilation and correct runtime power-domain behavior on i.MX94 platforms.
