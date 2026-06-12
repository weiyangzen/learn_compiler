# Research: sources/linux/arch/powerpc/perf/hv-gpci.h

## Purpose
This header defines the hypervisor GPCI counter-info version constants and capability bits, then delegates most of the event/format code generation to `req-gen/perf.h`. It is the compact contract that turns the external hypervisor request list into compile-time perf metadata.

## Important APIs/data structures
- `COUNTER_INFO_VERSION_CURRENT` pins the kernel-side default/spec version to `0x8`.
- The anonymous `enum` exposes capability-mask bits `HV_GPCI_CM_GA`, `HV_GPCI_CM_EXPANDED`, and `HV_GPCI_CM_LAB`.
- The preprocessor block around `#include "req-gen/perf.h"` sets `REQUEST_FILE`, `NAME_LOWER`, `NAME_UPPER`, and `ENABLE_EVENTS_COUNTERINFO_V6`, which instruct the generator to emit GPCI-specific helpers, event attributes, and accessors.

## Control flow
- There is no runtime control flow in this header. Its effect is purely compile-time: the macro definitions parameterize `req-gen/perf.h`, which expands into the event definitions and accessor helpers consumed by `hv-gpci.c`.

## Dependencies
- Depends on `../hv-gpci-requests.h` through the `REQUEST_FILE` macro.
- Depends on the code generator template `req-gen/perf.h`.
- Included directly by `hv-gpci.c`.

## Integration points
- Supplies the generated symbols that `hv-gpci.c` uses for sysfs event lists and event field extraction.
- Encodes the current counter-info version expected by the PMU probe path and exposes capability-bit names that align with hypervisor capability fields.

## Risks
- The generated interface is opaque from this file alone; if `hv-gpci-requests.h` or `req-gen/perf.h` changes shape, the consuming C file may silently pick up different symbols.
- `COUNTER_INFO_VERSION_CURRENT` is a hard-coded constant, so version skew with newer firmware revisions has to be handled elsewhere by runtime probing.

## Test/build signals
- Build signal is successful macro expansion of `req-gen/perf.h`; failures here would surface as missing generated symbols in `hv-gpci.c`.
- Runtime signal is indirect: `hv-gpci.c` compares firmware-reported versions against the generated event tables enabled by `ENABLE_EVENTS_COUNTERINFO_V6`.
