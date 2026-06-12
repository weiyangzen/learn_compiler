# Research: sources/linux/drivers/net/dsa/microchip/ksz_ptp.h

## Purpose
`ksz_ptp.h` declares the PTP/timestamping interface between the common KSZ DSA driver and the optional PTP implementation. It also supplies no-op or NULL stubs when `CONFIG_NET_DSA_MICROCHIP_KSZ_PTP` is disabled.

## Important APIs/Data Structures
- `KSZ_PTP_N_GPIO` defines two PTP GPIO pins.
- `enum ksz_ptp_tou_mode` tracks trigger output unit state: idle or periodic output.
- `struct ksz_ptp_data` stores PHC capabilities, registered clock pointer, pin config, serialization lock, cached clock time lock, cached time, active TOU mode, and saved perout schedule when PTP is enabled. In the disabled configuration it keeps only the lock member needed by common structures.
- Declared APIs include PHC lifecycle, ethtool timestamp info, hwtstamp get/set, TX/RX timestamp hooks, deferred transmit, and per-port PTP IRQ setup/free.
- Disabled-PTP stubs return success for lifecycle/IRQ setup and define DSA callback symbols as `NULL`.

## Control Flow
When PTP is enabled, `ksz_common.c` calls the real functions from `ksz_ptp.c` during setup, teardown, and DSA timestamp callbacks. When PTP is disabled, the common driver can still compile and register non-PTP switches because setup calls become no-ops and callback entries become NULL.

## Dependencies
- Depends on Linux `ptp_clock_kernel.h` only in the enabled branch.
- The public function signatures depend on DSA types, hwtstamp config types, `sk_buff`, `kthread_work`, and netlink extack types supplied through common kernel headers.
- Included by `ksz_common.h`, so its conditional declarations affect shared data structure layout.

## Integration Points
- `struct ksz_device` embeds `struct ksz_ptp_data`.
- `struct ksz_port` embeds timestamp fields only under the same Kconfig condition.
- `ksz_common.c` references the callback names unconditionally, relying on this header's stubs or NULL macros.

## Risks
- Enabled and disabled layouts differ; any common code accessing per-port PTP fields must remain inside the same Kconfig guards.
- The NULL macro style for DSA callbacks is intentional; replacing it with stub functions could advertise unsupported timestamping.
- Adding new PTP APIs requires both enabled prototypes and disabled stubs/macros.

## Test/Build Signals
- Compile the driver with PTP enabled and disabled to verify both branches.
- With PTP disabled, no PHC should be registered and timestamp DSA callbacks should be absent.
- With PTP enabled on capable chips, `ksz_ptp_clock_register()` should create a PHC and `ethtool -T` should report hardware timestamp capabilities.
