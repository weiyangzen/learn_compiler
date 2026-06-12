# Research: sources/linux/arch/powerpc/platforms/chrp/chrp.h

## Purpose
Acts as the minimal shared declaration header for CHRP-specific platform services. It gives other CHRP translation units access to NVRAM, RTC, time-init, and bridge-discovery entry points without exposing implementation details.

## Important APIs/Data Structures
Declares `chrp_nvram_init()`, `chrp_get_rtc_time()`, `chrp_set_rtc_time()`, `chrp_time_init()`, and `chrp_find_bridges()`. There are no structs or macros here; the value is the stable prototype surface.

## Control Flow
There is no runtime logic in this header. Its role in control flow is compile-time: it lets `setup.c` and related files call into `time.c`, `nvram.c`, and `pci.c` using consistent signatures.

## Dependencies
Implicitly depends on `struct rtc_time` being visible before inclusion or through surrounding includes. It also depends on the named implementations existing in the same platform directory.

## Integration Points
Used by CHRP platform files to bind the machine descriptor hooks to the concrete platform services. It is the small contract that keeps cross-file references out of ad hoc extern declarations.

## Risks
Header drift is the main risk: if a prototype changes in an implementation without a matching header update, the platform can accumulate mismatched declarations. Because the file is intentionally small, omissions are more likely than algorithmic bugs.

## Test/Build Signals
Compile-time type checking is the main signal; successful CHRP builds confirm the prototypes match their definitions. Any unresolved symbol or signature mismatch would surface quickly during compilation or linking.
