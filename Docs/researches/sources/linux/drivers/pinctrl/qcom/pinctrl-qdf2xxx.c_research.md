# Research: sources/linux/drivers/pinctrl/qcom/pinctrl-qdf2xxx.c

## Purpose

`pinctrl-qdf2xxx.c` is an ACPI-focused Qualcomm QDF2xxx TLMM client for the shared `pinctrl-msm` core. Unlike the device-tree TLMM tables in nearby Qualcomm drivers, it intentionally exposes GPIO service only and leaves pin mux/configuration to firmware. The driver constructs pin and group data at probe time from ACPI/device properties.

## Important APIs/Data Structures

- `MAX_GPIOS` limits supported GPIO numbering to 256 so the ACPI `gpios` property can be stored in a `u8` array.
- `NAME_SIZE` sizes generated names such as `gpio123`.
- `qdf2xxx_pinctrl_probe()` dynamically allocates:
  - `struct msm_pinctrl_soc_data`
  - `struct pinctrl_pin_desc` entries for all declared GPIO numbers
  - `struct msm_pingroup` entries for all declared GPIO numbers
  - per-exposed-GPIO name buffers
- Device properties:
  - `num-gpios` gives the total GPIO number space.
  - `gpios` lists the GPIOs that should actually be exposed.
- `qdf2xxx_acpi_ids[]` matches ACPI ID `QCOM8002`.

## Control Flow

Probe first reads and validates `num-gpios`, then counts and reads the `gpios` property. It allocates pinctrl, pin, group, and name arrays with devm-managed memory. It initializes every pin number and group pin pointer so indexes remain valid, then populates only the approved GPIOs with names, `npins = 1`, register offsets, and standard TLMM GPIO/interrupt bit positions. Finally it fills `pinctrl->pins`, `pinctrl->groups`, `npins`, `ngroups`, and `ngpios`, then delegates to `msm_pinctrl_probe()`.

The platform driver is registered at `arch_initcall()` time and is unregistered at module exit.

## Dependencies

- Linux ACPI and generic device-property APIs, especially `device_property_read_u32()`, `device_property_count_u8()`, and `device_property_read_u8_array()`.
- Devm allocation APIs for lifetime tied to the platform device.
- Shared Qualcomm TLMM implementation in `pinctrl-msm.h`.
- Firmware must provide valid `num-gpios` and `gpios` properties for the ACPI device.

## Integration Points

- ACPI ID `QCOM8002` binds this platform driver.
- The shared `pinctrl-msm` core supplies the gpiolib and irqchip behavior once dynamic SoC data has been built.
- UEFI/firmware remains responsible for pin mux and pin configuration; this driver only exposes selected TLMM lines as Linux GPIOs.

## Risks

- `gpios[]` values are not explicitly checked against `num_gpios` after being read. Firmware values outside the allocated group/pin array would lead to out-of-bounds writes during population.
- The `gpios` property count is validated against `num_gpios`, but duplicate GPIO entries would reuse the same group and name state without detection.
- Because pinmux functions are intentionally omitted, consumers expecting normal pinctrl states from Linux will not be served by this driver.
- Register offsets assume the QDF2xxx TLMM stride `0x10000 * gpio`; any hardware variant with a different stride would require different data.

## Test/Build Signals

- Compile coverage requires the ACPI-capable Qualcomm pinctrl configuration that includes this file.
- Runtime signals include successful probe on ACPI systems with `QCOM8002`, correct error messages for missing or invalid `num-gpios`/`gpios`, and gpiolib exposure only for the firmware-approved GPIO list.
- Negative testing should include invalid property values, especially zero counts, counts above 256, and GPIO entries that exceed `num-gpios`.
