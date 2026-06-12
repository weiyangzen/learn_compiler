# Research: sources/linux/drivers/net/ethernet/intel/e1000/e1000_ethtool.c

## Purpose
`e1000_ethtool.c` implements the ethtool interface for the legacy Intel PRO/1000 `e1000` driver. It exposes link settings, pause settings, message level, register dumps, EEPROM reads/writes, driver info, ring sizing, offline/online diagnostics, Wake-on-LAN, LED identify, interrupt coalescing, statistics, string sets, and timestamp info. The file ends by installing its `struct ethtool_ops` through `e1000_set_ethtool_ops()`.

## Important APIs/Data Structures
`struct e1000_stats` maps ethtool statistic names to either `struct e1000_adapter` fields or `struct net_device` fields. The `E1000_STAT()` and `E1000_NETDEV_STAT()` macros store the source type, field size, and offset. `e1000_get_ethtool_stats()` uses that table to copy 32-bit or 64-bit values into the ethtool data array.

`e1000_gstrings_stats` defines the exported statistic names, including hardware packet/byte counters, broadcast/multicast counts, error counters, flow-control counters, checksum offload counters, SMBus management counters, allocation failures, and Tx timeout/restart counts. `e1000_gstrings_test` defines five diagnostic names: register, EEPROM, interrupt, loopback, and link tests.

The file relies on `struct e1000_adapter`, `struct e1000_hw`, `struct e1000_tx_ring`, `struct e1000_rx_ring`, `struct e1000_tx_buffer`, and `struct e1000_rx_buffer` from `e1000.h` and `e1000_hw.h`. It also uses the adapter test rings (`test_tx_ring`, `test_rx_ring`) for loopback diagnostics.

The main exported integration API is `void e1000_set_ethtool_ops(struct net_device *netdev)`, which assigns the static `e1000_ethtool_ops` table to `netdev->ethtool_ops`.

## Control Flow
Link settings are read by `e1000_get_link_ksettings()`, which builds supported and advertised modes from media type, autoneg state, PHY address, carrier/link status, MDIX state, and current speed/duplex. `e1000_set_link_ksettings()` validates MDIX constraints, serializes on `__E1000_RESETTING`, updates autoneg or forced speed/duplex state, applies MDIX control, then resets the link by down/up if running or `e1000_reset()` if stopped.

Pause settings flow through `e1000_get_pauseparam()` and `e1000_set_pauseparam()`. The setter updates `adapter->fc_autoneg`, maps requested Rx/Tx pause into `hw->fc` and `hw->original_fc`, serializes on the reset bit, then either restarts the device for autonegotiated flow control or programs MAC flow control directly.

Register dump flow is `e1000_get_regs_len()` followed by `e1000_get_regs()`. The dump reports a fixed 32-word layout with MAC registers, ring registers, interrupt delay registers, PHY type, PHY-specific cable/polarity/error data, 1000T status, and management control for newer copper devices.

EEPROM flow is byte-oriented to ethtool but word-oriented to hardware. `e1000_get_eeprom()` validates nonzero length, computes first and last EEPROM words, reads either in a batch for SPI EEPROM or word-by-word otherwise, endian-converts, and copies the requested byte window. `e1000_set_eeprom()` validates nonzero length and magic, preserves leading/trailing partial words with read/modify/write, endian-converts, writes words back, and updates the EEPROM checksum when the checksum-covered range was touched.

Ring sizing flow in `e1000_set_ringparam()` rejects mini/jumbo rings, serializes on `__E1000_RESETTING`, stops the device if running, allocates replacement Tx/Rx ring arrays, clamps and aligns descriptor counts to hardware limits, propagates counts across active queues, and, if running, allocates resources for the new rings before freeing old resources and bringing the device back up. Error paths restore old rings and restart if needed.

Diagnostic flow begins in `e1000_diag_test()`. Offline mode sets `__E1000_TESTING`, saves link settings, runs the link test before reset, closes or resets the device, then runs register, EEPROM, interrupt, and loopback tests with resets between them. It restores link settings, resets again, clears testing state, and reopens the interface if it was running. Online mode only performs the link test and reports other tests as passed-by-default.

The register test writes patterns and set/check values into selected registers through `reg_pattern_test()`, `reg_set_and_check()`, `REG_PATTERN_TEST`, and `REG_SET_AND_CHECK`. The EEPROM test sums checksum-covered words. The interrupt test installs a temporary IRQ handler, masks/enables/forces interrupt causes, checks `adapter->test_icr`, then frees the IRQ. Loopback allocates test descriptor rings, programs Tx/Rx descriptors, configures MAC/PHY loopback by media and MAC type, transmits patterned frames, checks received buffers for known marker bytes, cleans loopback state, and frees DMA resources.

Wake-on-LAN flow uses `e1000_wol_exclusion()` to disable unsupported devices or ports. `e1000_get_wol()` starts with unicast/multicast/broadcast/magic support, applies exclusions and device wakeup capability, masks unsupported KSP3 unicast wake, and maps `adapter->wol` bits to ethtool options. `e1000_set_wol()` rejects unsupported wake classes, applies exclusions, maps requested options back into `adapter->wol`, and updates device wakeup enablement.

Coalescing flow supports only Rx usecs and only MAC types at least `e1000_82545`. `e1000_get_coalesce()` reports either adaptive/special setting values or converts interrupt rate to microseconds. `e1000_set_coalesce()` validates bounds and unsupported value 2, derives `adapter->itr` and `adapter->itr_setting`, and writes the hardware ITR register.

Statistics flow calls `e1000_update_stats()` before walking the stats mapping table. String-set flow copies either test names or stat names. LED identify flow calls setup/on/off/cleanup hardware helpers according to ethtool physical ID state. `e1000_nway_reset()` reinitializes the device under the normal locked reset path when the interface is running.

## Dependencies
The file depends on `e1000.h` for adapter state, ring constants, descriptor accessors, state bits, lifecycle/reset/resource prototypes, and logging macros. It depends on hardware helpers and register macros from the included hardware layer, including EEPROM access, PHY register access, reset, link setup, LED control, flow-control programming, link checks, and `er32()`/`ew32()` register I/O.

Linux subsystem dependencies include ethtool data structures, netdevice state, PCI IRQ and DMA APIs, SKB allocation, jiffies/time helpers, sleep/delay APIs, endian helpers, and device wakeup APIs.

## Integration Points
The netdev integration point is `e1000_set_ethtool_ops()`, normally called by the main driver during netdev setup. User space reaches every function here through ethtool operations on the registered network interface.

The file integrates tightly with main driver lifecycle functions: ethtool setters and diagnostics call `e1000_down()`, `e1000_up()`, `e1000_reset()`, `e1000_open()`, `e1000_close()`, `e1000_reinit_locked()`, resource setup/free helpers, stats update, link check, and PHY power-up.

Hardware integration is direct for diagnostics and register/EEPROM access: the code writes MAC registers, reads PHY registers, programs Tx/Rx descriptor rings for loopback, manipulates interrupt mask/cause registers, and toggles PHY loopback modes.

## Risks
Several operations are disruptive. Offline self-tests close or reset the interface, install a temporary interrupt handler, rewrite test registers, alter PHY loopback state, and allocate their own DMA rings. Any cleanup miss can leave interrupts, PHY state, or rings inconsistent.

`e1000_set_ringparam()` temporarily swaps `adapter->tx_ring` and `adapter->rx_ring` pointers. The function carefully restores old rings on failure and frees old resources only after new resources are allocated. Edits in this path risk leaks, double frees, or bringing the interface back with mismatched ring pointers.

EEPROM writes can change persistent device configuration. The magic check and checksum update are important safeguards, but partial-byte writes still rewrite whole EEPROM words after read/modify/write.

Reset serialization relies on `__E1000_RESETTING`, while diagnostics rely on `__E1000_TESTING`. Paths that sleep while waiting on these bits can block ethtool calls, and missing bit cleanup would wedge future operations.

Interrupt coalescing uses special meanings for values 0 through 4 and rejects value 2. Misinterpreting `itr` versus `itr_setting` can program an unintended interrupt rate.

The loopback receive polling condition is timing-sensitive and hardware-dependent. It depends on DMA sync operations, descriptor counts, and jiffies comparisons matching device behavior.

Wake-on-LAN support is device- and port-specific. The exclusion table prevents advertising unsupported wake modes; broadening support without hardware confirmation could expose options that do not work or break suspend behavior.

## Test/Build Signals
Build signals include successful compilation of `e1000_ethtool.o` as part of the `e1000-y` object list and successful linkage against symbols declared in `e1000.h` and implemented in the other e1000 objects.

Basic runtime signals are successful `ethtool -i`, `ethtool -k` timestamp info through `get_ts_info`, `ethtool -S` with all named stats present, `ethtool -g` and ring changes within supported limits, `ethtool -c/-C` on supported MAC types, link setting get/set behavior, pause setting get/set behavior, and LED identify state transitions.

Diagnostic signals include `ethtool -t <dev> online` performing a link-only test and `ethtool -t <dev> offline` running register, EEPROM, interrupt, loopback, and link tests while restoring interface state afterward.

EEPROM signals include correct magic in dumps, successful nonzero reads, rejection of zero-length reads/writes as coded, rejection of bad magic on writes, and checksum update when writing within the checksum-covered area.
