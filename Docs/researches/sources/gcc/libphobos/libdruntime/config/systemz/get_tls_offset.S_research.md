# Research: sources/gcc/libphobos/libdruntime/config/systemz/get_tls_offset.S

## Purpose
This file implements `__ibmz_get_tls_offset`, a System z helper that adapts IBM Z TLS offset lookup conventions so druntime can compute thread-local storage offsets reliably.

## Important APIs/data structures
- Exported symbol: `__ibmz_get_tls_offset`.
- Key ABI registers: `%r2` carries the argument/offset, `%r12` is the GOT pointer expected by `__tls_get_offset`, and `%r14/%r15` participate in call frame management.
- Separate code paths for `__s390x__` (z/Architecture) and 31-bit ESA mode.

## Control flow
- Adjusts `%r2` by subtracting the current GOT pointer so the callee’s expected re-addition becomes a no-op relative to the desired TLS descriptor.
- Saves call-preserved registers, calls `__tls_get_offset@PLT`, restores the saved return address/registers, and branches back to the original caller.
- CFI annotations describe the temporary frame so unwinding can cross the helper correctly.

## Dependencies
- Includes `../common/threadasm.S`.
- Depends on the platform TLS ABI, PLT call to `__tls_get_offset`, and correct GOT handling on System z/s390.

## Integration points
- Selected for `DRUNTIME_CPU_SYSTEMZ`, and shared indirectly with `s390` via the wrapper file.
- Supports druntime code paths that need TLS offsets rather than direct TLS variable access.

## Risks
- TLS/GOT conventions are highly ABI-specific; a small register or offset mistake will break all thread-local access on affected builds.
- The file is shared across multilib cases, so future divergence between 31-bit and 64-bit behavior increases maintenance pressure.

## Test/build signals
- Explicit dual code paths for 31-bit and 64-bit are the main build signal.
- Use of `.cfi_*` and `@PLT` shows the helper is expected to interoperate with both unwinding and dynamic linking.
