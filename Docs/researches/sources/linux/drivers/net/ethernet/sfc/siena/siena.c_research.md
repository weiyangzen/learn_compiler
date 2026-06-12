# Research: sources/linux/drivers/net/ethernet/sfc/siena/siena.c

## Purpose
`siena.c` is the chip-specific control file for SFC9000/Siena PF devices. It provides the `siena_a0_nic_type` operation table and implements Siena reset mapping, probe/remove, hardware initialization, RSS setup, MAC/statistics handling, MCDI shared-memory transport, WoL, PTP timestamp configuration, MTD partition discovery, and SR-IOV callback wiring.

## Important APIs/data structures
- `const struct efx_nic_type siena_a0_nic_type` is the central integration object consumed by the common Siena driver.
- `siena_probe_nic()` allocates `struct siena_nic_data`, initializes MCDI, resets the controller, allocates IRQ status DMA memory, reads board config, probes monitoring, and optionally probes SR-IOV.
- `siena_init_nic()` programs core RX/TX registers, RSS, event logging, flush event routing, user-event configuration, and common Falcon-architecture state.
- `siena_update_nic_stats()` and `siena_try_update_nic_stats()` read DMA MAC stats with generation guards and derive kernel `rtnl_link_stats64`.
- `siena_mcdi_request/poll_response/read_response/poll_reboot()` implement MCDI-over-Siena shared memory.
- `siena_get_wol()`, `siena_set_wol()`, and `siena_init_wol()` manage magic-packet WoL filters.

## Control flow
Probe allocates private NIC state, rejects FPGA variants, sets queue/channel limits, initializes and resets the management controller, configures WoL and IRQ-status DMA, reads NVRAM board capabilities, probes monitoring, and registers deferred PTP/SR-IOV setup. Initialization after reset handles MC assertions, programs TX/RX config registers, pushes RSS key and indirection table, enables MC event logging, disables user events until SR-IOV enables them, and calls common Falcon initialization.

Stats update loops up to 100 times waiting for a stable MC DMA generation. Reset mapping translates ethtool reset masks to `RESET_TYPE_WORLD` or `RESET_TYPE_ALL`. Removal reverses monitoring, DMA buffer, MC reset/detach/fini, and private state allocation. The MCDI transport writes header and payload into port-specific shared memory, rings a doorbell, polls for a response bit, reads response words, and detects MC reboot/assertion status.

## Dependencies
The file depends on Falcon-architecture register helpers, MCDI protocol definitions, Siena MC/port helpers, common stats helpers, PTP support, optional MTD support, optional SR-IOV support, RX common code, and hardware register definitions from `farch_regs.h`.

## Integration points
`siena_a0_nic_type` binds Siena-specific functions into common probe, reset, port, DMA queue, IRQ, TX, RX, event, filter, stats, MTD, PTP, and SR-IOV paths. `selftest.c` uses `test_chip` and `test_nvram` callbacks from this table. `siena_sriov.c` is exposed through the SR-IOV callbacks when `CONFIG_SFC_SIENA_SRIOV` is enabled.

## Risks
Register programming order is hardware-sensitive, especially TX/RX config, RSS, and MCDI shared-memory barriers. Stats generation handling must preserve ordering around DMA reads. WoL state must stay synchronized with MC filters across reset. The source snapshot includes duplicate tokens/braces and duplicated declarations in some ranges, which would be a direct build risk if not an artifact of the subset.

## Test/build signals
Probe logs identify invalid NVRAM, unsupported FPGA, SR-IOV probing, and IRQ-status DMA allocation. Self-test chip coverage runs `siena_test_chip()` register tests. Ettool stats and reset operations exercise stats/update/reset mapping. Build signals include successful construction of `siena_a0_nic_type` against `struct efx_nic_type` and availability of optional MTD/SR-IOV members under their configs.
