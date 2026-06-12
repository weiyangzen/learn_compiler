# Research: sources/linux/include/linux/lantiq.h

## Purpose
`lantiq.h` provides a small common include for Lantiq SoC code. It either includes SoC-specific declarations when Lantiq support is enabled or supplies harmless stubs for generic builds.

## Important APIs/Data Structures
When `CONFIG_LANTIQ` is set, the header includes `<lantiq_soc.h>`. Otherwise it defines fallback `LTQ_EARLY_ASC`, fallback `CPHYSADDR(a)`, and an inline `clk_get_fpi()` returning `NULL`.

## Control Flow
Control flow is compile-time conditional. Lantiq builds receive real platform declarations; non-Lantiq builds compile through references that can tolerate a null FPI clock or zero physical address conversion.

## Dependencies
The real path depends on the architecture/platform `lantiq_soc.h`. The stub path assumes `struct clk` is either forward-declarable from consumers or available through surrounding includes.

## Integration Points
Lantiq platform drivers and early console/clock users include this header to access SoC helpers while allowing shared code to compile outside Lantiq configurations.

## Risks
The stub `CPHYSADDR(a)` returning zero is only safe for code paths that are not executed on non-Lantiq systems. Consumers must handle `clk_get_fpi()` returning `NULL`. Hidden dependency on `struct clk` declarations may surface in stricter include-order builds.

## Test/Build Signals
Relevant signals are builds with and without `CONFIG_LANTIQ`. Runtime validation belongs to Lantiq boot, early serial, clock, and platform-device tests.
