# Research: sources/linux/tools/testing/selftests/mm/pkey-arm64.h

## Purpose
This header supplies arm64-specific protection-key operations for the generic pkey selftests. It maps the selftest's pkey abstraction onto arm64 POE/POR_EL0 permissions and signal-context handling.

## Important APIs/data structures
It defines arm64 pkey constants such as `NR_PKEYS`, `PKEY_BITS_PER_PKEY`, `PKEY_REG_ALLOW_ALL`, `PKEY_REG_ALLOW_NONE`, and POE encodings `POE_X`, `POE_RX`, and `POE_RWX`. Inline helpers include `__read_pkey_reg()`, `__write_pkey_reg()`, `pkey_bit_position()`, `set_pkey_bits()`, `get_pkey_bits()`, `get_arch_reserved_keys()`, and `aarch64_write_signal_pkey()`.

## Control flow
Generic pkey code includes this header through `pkey-helpers.h` when `__aarch64__` is defined. Reads and writes use inline assembly for the POR_EL0 system register. Permission conversion maps generic disable-access/write flags to arm64 POE encodings. Signal handlers can locate a `poe_context` in the reserved signal frame and update `por_el0` before returning.

## Dependencies
The header depends on `vm_util.h` for huge-page sizing and `../arm64/signal/testcases/testcases.h` for signal-frame context parsing helpers such as `GET_UC_RESV_HEAD()` and `get_header()`. It also assumes arm64 toolchains accept the named system register encoding used for POR_EL0.

## Integration points
It is consumed by `protection_keys.c` and `pkey_sighandler_tests.c` through `pkey-helpers.h`. It links generic pkey tests to arm64 kernel interfaces for `pkey_alloc`, `pkey_free`, `pkey_mprotect`, ptrace register sets, and signal-frame POE state.

## Risks
The header reports CPU pkey support as always present because there is no simple userspace probe here; unsupported kernels are expected to be caught later by syscall probing. Signal-frame parsing is sensitive to arm64 UAPI layout changes. Permission translation differs from x86's two-bit PKRU model, so generic tests depend on these overrides being exact.

## Test/build signals
Compile success on arm64 confirms the signal testcase headers and POR_EL0 assembly are available. Runtime support is validated indirectly when the pkey selftests can allocate keys, read/write POR_EL0, receive expected faults, and restore pkey state through signal or ptrace paths.
