# Research: sources/linux/drivers/net/ethernet/sfc/siena/nic.c

## Purpose
`nic.c` provides common Siena/Falcon-architecture NIC helpers for coherent DMA buffers, interrupt registration, register dumping, generic hardware-stat formatting, and RX no-descriptor-drop accounting.

## Important APIs/Data Structures
- `efx_siena_alloc_buffer()` and `efx_siena_free_buffer()` allocate/free DMA-coherent `struct efx_buffer` objects.
- `efx_siena_event_present()`, `efx_siena_event_test_start()`, and `efx_siena_irq_test_start()` support self-test event/interrupt verification.
- `efx_siena_init_interrupt()` and `efx_siena_fini_interrupt()` hook and unhook legacy, MSI, or MSI-X interrupts.
- `struct efx_nic_reg` and `struct efx_nic_reg_table` describe revision-gated register dump entries.
- `efx_siena_get_regs_len()` and `efx_siena_get_regs()` implement ethtool register dump sizing and capture.
- `efx_siena_describe_stats()` and `efx_siena_update_stats()` provide generic ethtool stat naming and DMA-buffer conversion.
- `efx_siena_fix_nodesc_drop_stat()` adjusts RX no-descriptor drop stats to exclude periods while the interface is down.

## Control Flow
Interrupt initialization first handles legacy mode separately. For MSI/MSI-X, it optionally allocates an RFS CPU rmap, then requests one IRQ per channel, adding RX channels to the rmap. Any failure unwinds requested IRQs and frees the rmap. Finalization frees the rmap and all registered IRQs according to the interrupt mode.

Register dump sizing and capture both iterate over fixed register and table descriptor arrays, filtering entries by `efx->type->revision`. Reads use 32-bit, SRAM 64-bit, or 128-bit register access depending on table stride.

Stats helpers iterate set bits in a mask. Names are copied through `ethtool_puts()`, while values are read from DMA buffers according to 16/32/64-bit descriptor widths and either stored or accumulated.

## Dependencies
- Includes local register and I/O definitions: `farch_regs.h`, `io.h`, and `workarounds.h`.
- Uses Linux PCI, interrupt, module, seq_file, and optional CPU rmap APIs.
- Depends on `struct efx_nic_type` interrupt and test callbacks.
- Uses `efx_reado()`, `efx_readd()`, `efx_sram_readq()`, and table read helpers for register dumps.

## Integration Points
- MAC stats setup in `mcdi_port_common.c` uses the DMA buffer helpers.
- Self-test code uses event/IRQ test helpers.
- Device open/close paths use interrupt init/fini.
- Ettool register and statistics paths use register dump and stats helpers.
- Stats correction feeds network statistics exposed to user space.

## Risks
- Interrupt setup must unwind exactly the IRQs that were successfully requested; errors in `n_irqs` accounting would leak or double-free IRQs.
- Register dump tables are revision-sensitive and contain intentionally omitted write-only/read-clear registers; adding hardware support requires careful table updates.
- `efx_siena_update_stats()` trusts descriptor offsets and widths; bad descriptors can read wrong DMA bytes.
- RX no-desc drop adjustment relies on monotonic hardware counters and interface-up transitions.

## Test/Build Signals
- Build validates register macro names against `farch_regs.h`.
- Interrupt self-tests should observe generated events/IRQs and update CPU fields.
- Ettool `--register-dump` length should match emitted data.
- Ettool stats should be stable, non-leaking, and use corrected RX no-desc drop values.
