# Research: sources/linux/drivers/net/ethernet/freescale/fman/fman_tgec.c

## Purpose
Implements the FMan 10G Ethernet controller (TGEC/XGEC) MAC backend, including register programming, phylink operations, interrupt exception handling, multicast hash filtering, pause control, timestamp enablement, and MAC initialization.

## Important APIs/data structures
The main exported entry is `tgec_initialization()`. Internal register layout is `struct tgec_regs`; configuration is `struct tgec_cfg`; runtime state uses this file's `struct fman_mac`. MAC callbacks assigned into `struct mac_device` include promiscuous mode, address change, hash add/remove, exception mask updates, all-multicast, timestamp, enable, and disable. `tgec_mac_ops` supplies phylink callbacks.

## Control flow
`tgec_initialization()` installs callbacks, converts legacy XGMII to XAUI, sets phylink capabilities, creates `fman_mac` state via `tgec_config()`, and calls `tgec_init()`. Init optionally resets the MAC, validates callbacks, programs the MAC address, applies errata masks, initializes registers, sets max frame length through FMan, allocates multicast/unicast hash tables, registers error interrupts, frees the config, and disables Tx ECC exceptions. Link-up configures pause behavior, updates speed, and sets Rx/Tx enable bits; link-down clears them.

## Dependencies
Depends on FMan core functions (`fman_reset_mac()`, `fman_set_mac_max_frame()`, interrupt registration, revision access), `mac.h`, `fman_mac.h`, phylink, CRC/bit-reversal helpers, big-endian MMIO, and hash table helpers declared elsewhere in the FMan MAC layer.

## Integration points
`mac.c` selects this backend for `fsl,fman-xgec` nodes. DPAA Ethernet accesses its callbacks through `struct mac_device`. Error callbacks route to the generic FMan MAC exception path.

## Risks
Register offsets and exception bit mappings are hardware-sensitive. Some enable/disable callbacks are no-ops, with actual data path gating handled in phylink link callbacks. Multicast hash deletion computes address differently from addition, which is a fragile area. Errata-specific behavior depends on FMan revision.

## Test/build signals
Build signal is resolving `tgec_initialization()` for `mac.c`. Runtime signals include probe logging the XGEC version, successful phylink XAUI setup, working link-up/down Rx/Tx bits, and no allocation failures for hash tables or exception registration.
