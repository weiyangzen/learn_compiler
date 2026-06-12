# Research: sources/linux/drivers/net/wireless/ti/wl18xx/main.c

## Purpose
Implements the wl18xx platform driver and lower-driver integration with wlcore. It provides chip identification, boot sequencing, firmware/config loading, hardware capability setup, TX/RX descriptor handling, firmware status conversion, rate/HT behavior, key spare-block handling, debugfs/scan/event/cmd op registration, and module parameters.

## Important APIs and Data Structures
- Static configuration includes rate index maps, default `struct wlcore_conf`, default `struct wl18xx_priv_conf`, partition table, register table, clock tables, HT capabilities, and interface combinations.
- `wl18xx_ops` is the central `struct wlcore_ops` implementation installed on `wl->ops`.
- Boot helpers include `wl18xx_identify_chip`, `wl18xx_set_clk`, `wl18xx_pre_boot`, `wl18xx_pre_upload`, `wl18xx_set_mac_and_phy`, `wl18xx_enable_interrupts`, and `wl18xx_boot`.
- Runtime helpers cover command triggering, event ack, TX block calculation/descriptor fill, RX alignment/length, checksum offload, firmware status conversion, rate masks, fuse MAC read, static data handling, key spare-block updates, link priority, and hardware address conversion.
- `wl18xx_probe` allocates wlcore hardware state with wl18xx private size and event mailbox size, assigns ops/partition table, and calls `wlcore_probe`.

## Control Flow
Probe allocates wlcore hardware, assigns wl18xx ops and partitions, then delegates common registration to wlcore. Setup initializes common capacity fields, loads config or defaults, applies module parameter overrides, sets HT capabilities based on configured mode/antennas, disables checksum callbacks if checksum offload is off, and derives 5 GHz availability.

Boot identifies the supported PG20 chip, sets firmware names and quirks, programs PLL/clock/top registers, prepares EEPROM-less and FDSP workarounds, optionally inverts IRQ polarity, uploads firmware via wlcore, writes MAC/PHY parameters to firmware memory, sets event masks, runs firmware, and enables interrupts.

Runtime operations are dispatched through `wl18xx_ops`: scans go to `scan.c`, events to `event.c`, TX completion to `tx.c`, commands to `cmd.c`, ACX features to `acx.c`, and debugfs to `debugfs.c`.

## Dependencies
- Heavily depends on wlcore common infrastructure: allocation/probe/remove, firmware loading, boot upload/run, IO/partition helpers, command transport, scan/event/TX/RX/PS helpers, debugfs, and mac80211 integration.
- Depends on wl18xx local headers for register addresses, ACX commands, event mailbox, scan, TX, IO, config, and private firmware status layouts.
- Uses Linux platform driver, module parameter, firmware, IRQ, Ethernet address, and mac80211/cfg80211 APIs.

## Integration Points
This file is the composition root for wl18xx. It binds the platform device ID `wl18xx`, exposes module metadata and firmware name, bridges firmware ABI structures to wlcore-neutral structures, and installs all hardware-specific callbacks. It also decides feature exposure such as HT caps, interface combinations, checksum offload, MIMO/wide rates, DFS radar widths, and 5 GHz support.

## Risks
- Boot sequencing is order-sensitive: partition selection, PLL programming, FDSP workaround, firmware upload, PHY config write, event mask setup, firmware run, and interrupt enable must remain ordered.
- Firmware status conversion branches on firmware major version; wrong layout selection corrupts status parsing and TX completion.
- `wl18xx_ops` is modified at setup time when checksum is disabled, so ops state is global to the module rather than per-device.
- Module parameter overrides can create invalid board/antenna/HT combinations if validation is incomplete.
- Spare-block accounting around GEM/TKIP keys must stay balanced across set/disable paths.
- `wl18xx_get_pg_ver` and MAC fuse reads depend on correct partition transitions.

## Test/Build Signals
- Build signals include platform driver compilation, ops table type checks, `BUILD_BUG_ON` capacity/config checks, and module metadata.
- Runtime signals include successful probe, chip ID logs, firmware version validation, PHY firmware version log, config load/fallback messages, successful boot, interrupt delivery, TX/RX traffic, scan/event behavior, and debugfs visibility.
