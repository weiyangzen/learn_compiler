# Research: sources/linux/drivers/net/ethernet/sfc/io.h

## Purpose
Provides low-level MMIO helpers for SFC NIC register access, including 32-bit and 128-bit CSR reads/writes, page-mapped VI register addressing, table register access, and architecture-dependent qword/PIO feature macros.

## Important APIs/data structures
- `efx_reg()` calculates a register offset from `efx->reg_base`.
- `_efx_writed()`, `_efx_readd()`, `_efx_writeq()`, and `_efx_readq()` wrap raw MMIO primitives.
- `efx_writeo()` and `efx_reado()` access normal 128-bit CSRs under `efx->biu_lock`.
- `efx_writed()` and `efx_readd()` access 32-bit registers without BIU locking.
- `efx_writeo_table()` and `efx_reado_table()` address indexed 128-bit table entries.
- `efx_paged_reg()`, `efx_writeo_page()`, and `efx_writed_page()` handle VI-stride page-mapped registers with build-time register allowlists.

## Control flow
128-bit normal CSR access logs the transaction, locks `biu_lock`, writes or reads qwords on 64-bit builds where enabled, otherwise dwords, then unlocks. Dword access logs and performs a single raw MMIO operation without locking. Page helpers convert a page and register into a byte offset using `vi_stride`; macros enforce that only known descriptor/event registers are used with special page writes.

## Dependencies
- Linux `io.h` raw MMIO primitives and spinlocks.
- Driver register types and formatting macros such as `efx_oword_t`, `efx_dword_t`, `EFX_OWORD_FMT`, and `EFX_DWORD_FMT` from including driver headers.
- `struct efx_nic` fields: `membase`, `reg_base`, `vi_stride`, `biu_lock`, and `net_dev`.

## Integration points
- EF10/EF100 NIC code uses these helpers for host-visible control/status register access.
- TX/RX/event queue hardware code uses page-mapped descriptor update and event queue pointer registers.
- Debug logging integrates with `netif_vdbg()` categories.

## Risks
- Locking rules distinguish normal 128-bit CSRs from special write-only descriptor update registers; using the wrong helper can produce torn or unintended hardware writes.
- `__raw_readl/write*` ordering semantics are low-level; callers must understand any required barriers outside these helpers.
- Register allowlists in macros are compile-time safeguards but require maintenance when new page-mapped registers are added.
- `EFX_USE_PIO` is restricted to x86_64 with write-combining support due to hardware write-alignment requirements.

## Test/build signals
- Compile-time `BUILD_BUG_ON_ZERO()` catches invalid page-register constants.
- Runtime debug logs expose register addresses and values when verbose hardware logging is enabled.
- Architecture/config builds exercise qword versus dword MMIO paths and PIO feature selection.
