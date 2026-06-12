# Research: sources/linux/drivers/gnss/mtk.c

## Purpose
- Implements Mediatek-compatible serial GNSS receiver support using the generic GNSS serial helper.
- Handles regulator-based power control for receivers such as `globaltop,pa6h`.

## Important APIs/Data Structures
- `struct mtk_data` stores `vcc` and optional `vbackup` regulators.
- `mtk_set_power()` maps GNSS serial PM states to regulator enable/disable operations.
- `mtk_probe()` allocates `struct gnss_serial`, sets GNSS type `GNSS_TYPE_MTK`, acquires regulators, enables backup power, and registers the GNSS device.

## Control Flow
- Probe allocates serial helper state with private MTK data, installs `mtk_gserial_ops`, and resolves required/optional regulators.
- Optional backup regulator is enabled for device retention before the GNSS device is registered.
- Runtime/system PM is delegated through `gnss_serial_pm_ops`, which calls `mtk_set_power()`.
- Remove deregisters the GNSS device, disables backup power if present, and frees helper state.

## Dependencies
- Depends on serdev, regulator framework, OF matching, GNSS core, and `serial.h`.
- Binds to OF compatible `globaltop,pa6h`.

## Integration Points
- Uses the generic GNSS serial transport for UART I/O and character-device registration.
- Supplies vendor-specific power behavior through `struct gnss_serial_ops`.

## Risks
- Missing required `vcc` regulator prevents probe.
- Backup regulator is enabled outside runtime PM and must be disabled on failure/remove.
- Power state changes are simple regulator toggles; hardware needing reset or wake sequencing would need additional logic.

## Test/Build Signals
- Build success checks GNSS serial helper and regulator APIs.
- Runtime signals include successful probe from device tree, `/dev/gnssN` with MTK type, `vcc` toggling on open/runtime resume, and backup regulator cleanup on remove.
