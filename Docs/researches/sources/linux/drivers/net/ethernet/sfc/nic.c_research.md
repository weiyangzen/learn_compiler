# Research: sources/linux/drivers/net/ethernet/sfc/nic.c

## Purpose
This file contains generic NIC utilities shared by SFC hardware families: coherent DMA buffer allocation, event/IRQ self-test support, interrupt hook/unhook logic, ethtool register dump helpers, MAC statistics copying/conversion, and RX no-descriptor drop accounting adjustment.

## Important APIs/Data Structures
- `efx_nic_alloc_buffer()` and `efx_nic_free_buffer()` allocate/free coherent DMA buffers described by `struct efx_buffer`.
- `efx_nic_event_present()`, `efx_nic_event_test_start()`, and `efx_nic_irq_test_start()` support diagnostics.
- `efx_nic_init_interrupt()` and `efx_nic_fini_interrupt()` manage legacy/MSI/MSI-X IRQ registration and optional RFS CPU rmap setup.
- Register dump metadata uses `struct efx_nic_reg` and `struct efx_nic_reg_table` plus revision ranges.
- `efx_nic_describe_stats()`, `efx_nic_copy_stats()`, and `efx_nic_update_stats()` expose generic stats handling.
- `efx_nic_fix_nodesc_drop_stat()` hides drops accumulated while the netdev was down.

## Control Flow
Interrupt initialization chooses legacy IRQ handling when MSI is not in use; otherwise it optionally creates an RX CPU rmap, then requests one IRQ per channel and unwinds already-requested IRQs on failure. Finalization frees the CPU rmap and all registered IRQs based on the saved interrupt mode.

Register dump length and content are computed by filtering static register/table descriptors by hardware revision. Stats copying reads the firmware DMA generation word, copies the whole buffer with barriers, checks that start and end generation match, and retries for up to about 10 ms before returning zeroed stats with `-EIO`. Stats update walks enabled descriptor bits and converts 16/32/64-bit little-endian fields into `u64` counters.

## Dependencies
The file depends on PCI DMA APIs, Linux IRQ APIs, optional `CONFIG_RFS_ACCEL` CPU rmap support, SFC register access helpers in `io.h`, EF10 register definitions, MCDI stats generation constants, and the `struct efx_nic_type` interrupt/test callbacks.

## Integration Points
Port/stat code uses the coherent buffer helpers for MAC stats. Probe/start paths use interrupt init/fini. Ettool register and stats operations use register dump and stats conversion helpers. Self-test paths use event and IRQ test helpers.

## Risks
Interrupt setup has several partial-failure unwind paths; mistakes can leak IRQs or CPU rmap state. `efx_nic_copy_stats()` assumes the firmware-maintained generation fields follow the documented protocol and that `efx->num_mac_stats` matches the allocated buffer. Register dump tables are revision-sensitive and must stay aligned with hardware definitions.

## Test/Build Signals
Build with and without `CONFIG_RFS_ACCEL` exercises both interrupt code paths. Runtime signals include successful legacy/MSI/MSI-X IRQ registration, IRQ/event self-tests, ethtool register dumps with expected lengths, stable MAC stats under concurrent DMA updates, and no-descriptor drop counters that do not include periods while the interface is down.
