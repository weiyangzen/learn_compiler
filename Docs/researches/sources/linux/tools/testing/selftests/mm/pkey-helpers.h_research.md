# Research: sources/linux/tools/testing/selftests/mm/pkey-helpers.h

## Purpose
This shared header defines the generic support layer for memory protection key selftests. It centralizes debug output, assertion handling, syscall declarations, architecture dispatch, pkey-register bit manipulation, alignment helpers, and support detection.

## Important APIs/data structures
Key macros and helpers include `pkey_assert()`, `sigsafe_printf()`, `dprintf0` through `dprintf4`, `read_pkey_reg()`, `write_pkey_reg()`, `set_pkey_bits()`, `get_pkey_bits()`, `siginfo_get_pkey_ptr()`, `kernel_has_pkeys()`, and `is_pkeys_supported()`. The header defines kernel-style integer aliases, `PTR_ERR_ENOTSUP`, `PKEY_MASK`, `PKEY_UNRESTRICTED`, and alignment/stringification macros.

## Control flow
After declaring shared functions implemented by the C tests and `pkey_util.c`, the header includes exactly one architecture header based on `__i386__`, `__x86_64__`, `__powerpc64__`, or `__aarch64__`. Generic fallback bit helpers are compiled unless the architecture header overrides them. `read_pkey_reg()` compares hardware state against `shadow_pkey_reg`, while `write_pkey_reg()` updates both hardware and shadow state.

## Dependencies
It depends on `kselftest.h`, Linux pkey-related UAPI definitions, and the architecture-specific headers `pkey-x86.h`, `pkey-powerpc.h`, or `pkey-arm64.h`. Callers must provide globals such as `dprint_in_signal`, `test_nr`, `iteration_nr`, and `shadow_pkey_reg`, plus abort and fault-check hooks.

## Integration points
Both `protection_keys.c` and `pkey_sighandler_tests.c` include this header, while `pkey_util.c` implements the syscall wrappers it declares. The helper layer is the compatibility boundary that lets common test logic run on different pkey hardware models.

## Risks
The shadow-register assertion is valuable but brittle: any legitimate kernel, signal, ptrace, or syscall change to the pkey register must be reflected in `shadow_pkey_reg` or tests abort. `siginfo_get_pkey_ptr()` falls back to hard-coded offsets when `si_pkey` is unavailable, making architecture ABI drift risky.

## Test/build signals
Build success proves a supported architecture branch was selected and all externs are supplied by the linked test. Runtime success is visible when `is_pkeys_supported()` passes, pkey register reads match the shadow state, and failing assertions produce contextual test and iteration numbers.
