# Research: sources/linux/drivers/hwmon/gxp-fan-ctrl.c

## Purpose

This platform hwmon driver exposes the HPE GXP fan controller. It reports fan presence-derived enable state, fan fault status, and PWM values for up to eight fans, and allows PWM writes.

## Important APIs/Data Structures

- `struct gxp_fan_ctrl_drvdata` stores three MMIO mappings: PWM base, platform-register block, and function-two status block.
- `fan_installed()`, `fan_failed()`, and `fan_enabled()` interpret installation, failure, and power-state bits.
- `gxp_fan_ctrl_ops` implements generated hwmon read/write/visibility callbacks.
- `gxp_fan_ctrl_info` defines eight fan channels and eight PWM channels.

## Control Flow

- `gxp_fan_ctrl_probe()` allocates state, maps the unnamed PWM resource, maps named `pl` and `fn2` resources, and registers a hwmon device named `hpe_gxp_fan_ctrl`.
- Fan reads dispatch to `gxp_fan_read()`, which returns `fan_enable` or `fan_fault`.
- PWM reads return zero if platform power is off or the fan is absent; otherwise they read the channel byte from the PWM base.
- PWM writes validate the 0-255 range and write one byte to `base + channel`.

## Dependencies

- platform resource mapping helpers and MMIO accessors.
- hwmon generated attributes.
- OF match table with compatible `hpe,gxp-fan-ctrl`.

## Integration Points

- The device tree must provide the primary resource plus named resources `pl` and `fn2`.
- hwmon exposes `fan[1-8]_enable`, `fan[1-8]_fault`, and `pwm[1-8]`.
- The platform power bit gates both fan enable interpretation and PWM readback to avoid reporting stale values.

## Risks

- PWM writes are not gated by fan presence or power state, so userspace can write a channel even when reads would report zero.
- Channel count is fixed at eight; resource sizing is trusted by byte offset use.
- Power-state semantics depend on bit 24 of the `fn2` status register; wrong firmware description would suppress valid data.
- Fault and installation fields are byte-sized and indexed by fan number, so bit ordering must match hardware.

## Test/Build Signals

- Build should resolve platform MMIO, OF, and hwmon APIs.
- Probe tests should verify failures for missing base, `pl`, or `fn2` resources.
- Runtime tests should cover platform power off, fan absent, fan installed, fault bit set, and valid/invalid PWM writes.
- Attribute visibility should show read-only fan attributes and read-write PWM attributes for all eight channels.
