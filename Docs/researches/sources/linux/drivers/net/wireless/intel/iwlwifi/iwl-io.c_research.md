# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/iwl-io.c

## Purpose
`iwl-io.c` implements common register I/O helpers layered over the transport backend. It adds tracing, NIC-access locking, polling, periphery register access, FH/RFH debug dumps, NIC activation, and synchronized NMI/error triggering.

## Important APIs/Data Structures
- MMIO wrappers: `iwl_write8()`, `iwl_write32()`, `iwl_write64()`, and `iwl_read32()`.
- Polling helpers: `iwl_poll_bits_mask()`, `iwl_poll_direct_bit()`, and `iwl_poll_prph_bit()`.
- NIC-access helpers: `iwl_read_direct32()`, `iwl_write_direct32()`, `iwl_write_direct64()`, `iwl_read_prph()`, `iwl_write_prph_delay()`, and no-grab variants for callers that already hold access.
- Error/debug helpers: `iwl_force_nmi()`, `iwl_dump_fh()`, `iwl_trans_activate_nic()`, and `iwl_trans_sync_nmi_with_addr()`.
- Local `struct reg` describes whether RFH dump entries are 32-bit or 64-bit stride tables.

## Control Flow
Simple register accessors trace then delegate to `iwl_trans_*`. Direct and periphery accessors first acquire NIC access through `iwl_trans_grab_nic_access()`, perform I/O, and release it; failed reads return hardware-timeout sentinel values. Pollers loop every 10 microseconds until masked bits match or timeout. `iwl_dump_fh()` selects RFH multi-queue or legacy FH dump based on `trans->mac_cfg->mq_rx_supported`; it either allocates a debugfs buffer or logs values. NMI forcing picks different registers for pre-9000, 9000-to-AX210, AX210-to-BZ, and BZ+ devices.

## Dependencies
The file depends on `iwl-trans.h` backend hooks, `iwl-csr.h`, `iwl-prph.h`, `iwl-fh.h`, tracing in `iwl-devtrace.h`, and PCIe gen1/2 activation internals.

## Integration Points
It is the common I/O surface for transport setup, scheduler programming, NVM parsing MAC reads, firmware error handling, and debugfs/error dump collection. Exported symbols allow other iwlwifi modules to use the same traced and locked access pattern.

## Risks
Using no-grab periphery helpers without holding NIC access can race with power management or reset. Polling with too short a timeout can create false failures, while too long can stall critical paths. NMI triggering is family-specific; an incorrect device-family branch can fail to interrupt firmware or hit the wrong doorbell. Debug dump allocation sizes must match formatting assumptions.

## Test/Build Signals
Compile signals include exported symbol resolution and `CONFIG_IWLWIFI_DEBUGFS` branches. Runtime signals include valid tracepoints, successful `iwl_trans_activate_nic()`, meaningful FH/RFH dumps, and firmware-error reset flows where `iwl_trans_sync_nmi_with_addr()` observes and clears the expected interrupt bit.
