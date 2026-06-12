# Research: sources/linux/drivers/infiniband/hw/hfi1/aspm.h

## Purpose

`aspm.h` declares the HFI1 ASPM mode contract and public ASPM management APIs. It also provides the fast inline receive-context hook that avoids calling into dynamic ASPM code when a context does not support interrupt-driven ASPM handling.

## Important APIs and Data Structures

- External `uint aspm_mode` is the module-parameter-backed global mode.
- `enum aspm_mode` defines disabled, enabled, and dynamic ASPM behavior.
- Public functions include `aspm_init`, `aspm_exit`, `aspm_hw_disable_l1`, `__aspm_ctx_disable`, `aspm_disable_all`, and `aspm_enable_all`.
- Inline `aspm_ctx_disable` checks `rcd->aspm_intr_supported` with `likely()` and calls `__aspm_ctx_disable` only for dynamic-capable contexts.

## Control Flow

Callers use `aspm_init` during device setup, then use `aspm_ctx_disable` from receive interrupt paths. The inline function makes the common unsupported path return immediately. Device or context lifecycle code can force ASPM off with `aspm_disable_all`, restore configured behavior with `aspm_enable_all`, and directly disable hardware L1 with `aspm_hw_disable_l1`.

## Dependencies

The header includes `hfi.h` for `struct hfi1_devdata` and `struct hfi1_ctxtdata`. It depends on the context structure exposing `aspm_intr_supported`, which is initialized by `aspm.c`.

## Integration Points

Interrupt handling code should include this header for `aspm_ctx_disable`. Device initialization/removal and power-management code use the declared lifecycle functions. The module parameter and enum values must stay aligned with `aspm.c` descriptions and behavior.

## Risks

- `aspm_exit` is declared here but not present in the listed `aspm.c` content, so its definition must exist elsewhere or builds will fail if referenced without an implementation.
- The inline fast path assumes `rcd` is valid and that `aspm_intr_supported` is stable enough for lockless checking.
- Enum numeric values are user visible through the `aspm` module parameter; changing them would alter existing configuration behavior.

## Test and Build Signals

- Build signal: all callsites must see matching prototypes, especially for `aspm_exit`.
- Interrupt-path tests should confirm unsupported contexts return through the inline path without taking locks.
- Module-parameter tests should verify values 0, 1, and 2 map to disabled, enabled, and dynamic behavior exactly as declared.
