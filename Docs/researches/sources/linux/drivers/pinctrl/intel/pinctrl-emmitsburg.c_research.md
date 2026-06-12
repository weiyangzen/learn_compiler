# Research: sources/linux/drivers/pinctrl/intel/pinctrl-emmitsburg.c

## Purpose

This file provides the Intel Emmitsburg PCH pinctrl/GPIO static description. It maps the PCH's large pin list into pad groups and communities for the generic Intel pinctrl core.

## Important APIs/Data Structures

- `EBG_*` macros define common register offsets: PAD_OWN at `0x0a0`, PADCFGLOCK at `0x100`, HOSTSW_OWN at `0x130`, GPI_IS at `0x200`, and GPI_IE at `0x210`.
- `ebg_pins` defines 262 pins across groups such as GPP_A/B/C/D/E/H/J/I/L/M/N, SPI, JTAG, and server/NAC/GBE related signals.
- `ebg_community0_gpps` through `ebg_community5_gpps` split the pin list into GPPs with explicit GPIO bases.
- `ebg_communities` describes five hardware communities mapped to BARs 0 through 4. The naming skips community 2 in source variable names but still maps array entries sequentially.
- `ebg_soc_data` contains pins and communities only; it has no explicit pinmux group/function tables.

## Control Flow

ACPI HID `INTC1071` carries a pointer to `ebg_soc_data`. The platform driver's `.probe` uses `intel_pinctrl_probe_by_hid`, so the generic core retrieves match data directly and performs resource mapping, pad group copying, pinctrl registration, GPIO chip registration, IRQ setup, and PM setup.

## Dependencies

This descriptor depends on `pinctrl-intel.h` and imports `PINCTRL_INTEL`. It also depends on the platform device exposing enough MMIO resources for all community BAR numbers and one IRQ resource for the shared GPIO interrupt path.

## Integration Points

The integration boundary is the `intel_pinctrl_soc_data` contract. ACPI identifies the device, the shared core maps each community's `barno`, reads capability and PADBAR registers, derives supported features, and creates GPIO ranges from the GPP table. GPIO consumers interact through gpiolib offsets derived from the explicit GPIO bases.

## Risks

This file is data-heavy, so off-by-one pin ranges and GPIO base mistakes are the main risks. The community array uses BAR numbers 0 to 4 while source variable names include `community3`, `community4`, and `community5`; future edits could confuse logical hardware community numbering with array indexing. Since no mux group/function data exists, pinmux support is limited to generic GPIO/pad handling. Server-oriented signals such as NCSI, GBE, JTAG, and management pins are likely firmware-sensitive; accidental ownership or lock assumptions can lead to `-EBUSY` or unusable GPIO lines.

## Test/Build Signals

Build should confirm `MODULE_IMPORT_NS("PINCTRL_INTEL")` resolves and `INTC1071` is exported through `MODULE_DEVICE_TABLE`. Runtime validation should check successful probe, expected pin count of 262, five MMIO resources mapped, GPIO chip ranges matching all GPP tables, IRQ delivery from each community, and debugfs pin names matching the server signal list.
