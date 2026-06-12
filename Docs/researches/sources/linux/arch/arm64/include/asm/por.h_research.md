# Research: sources/linux/arch/arm64/include/asm/por.h

## Purpose
This header provides minimal helpers for the Permission Overlay Extension register layout used by arm64 protection keys. It lets higher-level code interpret a `POR_ELx` register value as read/write/execute permission for a given pkey index.

## Important APIs/data structures
The file exports `POR_EL0_INIT` as the initial EL0 overlay state and three inline helpers: `por_elx_allows_read()`, `por_elx_allows_write()`, and `por_elx_allows_exec()`. All three derive a 4-bit permission value using `POR_ELx_PERM_GET(pkey, por)` and then test the relevant `POE_R`, `POE_W`, or `POE_X` bit.

## Control flow
Each helper is straightforward: extract the permission nibble for a pkey, then test whether the requested access bit is set. There is no branching beyond that. The larger control flow lives in callers such as page-table access checks, which decide when to consult POR state.

## Dependencies
The header depends on `asm/sysreg.h` for `POR_ELx_PERM_GET`, `POR_ELx_PERM_PREP`, and the `POE_*` permission constants.

## Integration points
`asm/pgtable.h` uses these helpers inside `por_el0_allows_pkey()` when protection overlays are enabled. Together with `asm/pkeys.h` and the PTE PO index field, this header helps translate VMA/pkey assignment into actual EL0 access decisions.

## Risks
The main risk is semantic drift between the POR bit encoding here and the actual hardware register format. Because the helpers are tiny, the larger danger is that callers misuse them by passing the wrong pkey index or consulting POR state when overlays are disabled.

## Test/build signals
Coverage is indirect through POE-enabled systems and pkey access tests. There are no direct assertions here; validation comes from correct enforcement of read/write/execute overlays in user mappings.
