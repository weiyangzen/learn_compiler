# Research: sources/gcc/libgomp/config/nvptx/affinity-fmt.c

## Purpose
Adapts libgomp's generic affinity-formatting support to NVPTX device limitations.

## Important APIs/Data Structures
- Undefines `HAVE_GETPID` and `HAVE_GETHOSTNAME` because nvptx newlib does not actually provide those interfaces despite configure results.
- Redefines `fwrite` to `write(1, ...)`.
- Includes shared implementation `../../affinity-fmt.c`.

## Control Flow
- No standalone runtime logic beyond macro substitution; the included generic source sees a device-constrained environment.

## Dependencies
- Includes `libgomp.h`, standard C headers, optional `unistd.h`/`inttypes.h`, and optional `<sys/utsname.h>`.

## Integration Points
- Ensures any affinity-format output emitted on the device uses APIs available in nvptx newlib and routes bytes to stdout.

## Risks
- Macro rewriting of `fwrite` assumes writes always target stdout and ignores stream identity.
- The configure-result overrides must stay synchronized with the actual device libc capabilities.

## Test/Build Signals
- Build success with the included shared source is the main signal.
- Runtime signal is that affinity-format routines print successfully on device without unresolved libc calls.
