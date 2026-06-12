# Research: sources/linux/drivers/thunderbolt/quirks.c

## Purpose

`quirks.c` centralizes hardware-specific Thunderbolt/USB4 switch adjustments. It matches switches by hardware vendor/device IDs and optional DROM vendor/device IDs, then applies small targeted hooks that correct known behavior or policy differences.

## Important APIs and Data Structures

- Public API: `tb_check_quirks(struct tb_switch *sw)`.
- Match table: `struct tb_quirk` with `hw_vendor_id`, `hw_device_id`, `vendor`, `device`, and hook pointer.
- Hook functions: `quirk_force_power_link()`, `quirk_dp_credit_allocation()`, `quirk_clx_disable()`, `quirk_usb3_maximum_bandwidth()`, and `quirk_block_rpm_in_redrive()`.
- Quirk flags set include `QUIRK_FORCE_POWER_LINK_CONTROLLER`, `QUIRK_NO_CLX`, and `QUIRK_KEEP_POWER_IN_DP_REDRIVE`.

## Control Flow

`tb_check_quirks()` iterates the static quirk table after switch identity is available. A zero field in the table acts as a wildcard; nonzero fields must match the switch hardware or DROM identity. Each matching hook runs in table order, so multiple quirks can apply to the same switch.

Individual hooks mutate switch or port state. Some set switch quirk flags, one adjusts minimum DisplayPort main credits, and one walks USB3 downstream ports to cap maximum bandwidth.

## Dependencies

- `tb.h` for `struct tb_switch`, port iteration, switch classification helpers, PCI device IDs, quirk flags, and logging.
- Depends on switch initialization having populated hardware config, DROM vendor/device fields, NVM version, port list, and credit metadata where relevant.

## Integration Points

- Called by `tb_switch_add()` after DROM read, port initialization, and before default link/link-management setup completes.
- Quirk flags are later consumed by link-controller, runtime PM, DP redrive, and NVM authentication flows.
- USB3 bandwidth quirk modifies `port->max_bw`, which affects later USB3 tunnel bandwidth decisions.

## Risks

- Match table ordering matters when multiple quirks mutate related fields.
- Some hooks depend on data that may be absent or fallback-populated, such as NVM version or DROM vendor/device IDs.
- Broad wildcard matches can affect future hardware sharing IDs but not the same limitation.
- Quirks are intentionally device-specific; expanding them without clear hardware evidence can hide real bugs elsewhere.

## Test and Build Signals

- Build validates quirk flag and PCI ID definitions from Thunderbolt headers.
- Runtime debug logs identify hook execution with `%ps`, plus hook-specific messages.
- Hardware coverage should verify affected devices expose expected link power behavior, DP credit values, USB3 bandwidth caps, and runtime PM behavior.
