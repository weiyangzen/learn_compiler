# Research: sources/linux/drivers/net/ethernet/xscale/ptp_ixp46x.c

## Purpose
This file implements the IXP46x PTP hardware clock provider. It maps the IXP46x time-sync register block, registers a `ptp_clock`, handles external timestamp interrupts, supports time/frequency adjustment, and exports discovery for the Ethernet driver.

## Important APIs and Data Structures
- `struct ixp_clock` stores the mapped registers, registered `ptp_clock`, `ptp_clock_info`, external timestamp enable flags, and master/slave IRQs.
- `ptp_ixp_caps` defines the PTP clock operations: `adjfine`, `adjtime`, `gettime64`, `settime64`, and `enable`.
- `ixp_systime_read()` and `ixp_systime_write()` convert between hardware system-time registers and nanoseconds using `TICKS_NS_SHIFT`.
- `isr()` handles slave/master snapshot events and reports `PTP_CLOCK_EXTTS` events.
- `ixp46x_ptp_find()` is exported for Ethernet timestamp consumers to obtain the register block and PHC index.

## Control Flow
`ptp_ixp_probe()` maps the platform resource, obtains master and slave IRQs, copies the static PTP capabilities, registers the PTP clock, installs a devm unregister action, initializes addend/target/event registers, and requests both IRQs. The ISR reads the event register, acknowledges slave/master snapshot bits and the target-time pending bit, and sends external timestamp events when the corresponding extts index is enabled. Clock operations adjust the addend for frequency, atomically adjust or set system time under `register_lock`, and toggle external timestamp enable flags. `ixp46x_ptp_find()` validates the CPU type, returns the global registered state, and defers consumers until the PTP clock exists.

## Dependencies
The driver depends on platform/OF binding `intel,ixp46x-ptp-timer`, PTP clock kernel APIs, raw MMIO access, IRQ APIs, IXP4xx CPU detection, and register definitions from `ixp46x_ts.h`. It is built only when the XScale Kconfig PTP option is enabled.

## Integration Points
The Ethernet driver calls `ixp46x_ptp_find()` to enable per-port hardware timestamping and report PHC index through ethtool. The sibling Makefile orders this object before `ixp4xx_eth.o` to reduce deferred probing. Userspace sees the registered PHC via the PTP class device and external timestamp events through the PTP API.

## Risks
The implementation uses a single global `ixp_clock`, so it assumes one hardware timer instance. `ixp46x_ptp_find()` computes the PHC index before checking `ptp_clock` for NULL, which is sensitive to call ordering. The ISR acknowledges `TTIPEND` because it appears always set, so event handling depends on hardware behavior. Raw register access and time reads/writes require `register_lock` for multiword consistency. External timestamp enable flags are simple integers updated without a separate lock.

## Test and Build Signals
Build should be verified with `CONFIG_PTP_1588_CLOCK_IXP46X` enabled alongside `CONFIG_IXP4XX_ETH`. Runtime signals include successful platform probe, PHC registration, IRQ request success, valid PHC index from the Ethernet driver, `ptp4l`/PTP clock reads, frequency/time adjustments, and external timestamp events on both supported indices. Disabled PTP builds should use the header stub and leave Ethernet timestamping unsupported.
