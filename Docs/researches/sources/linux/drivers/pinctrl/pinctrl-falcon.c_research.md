# Research: sources/linux/drivers/pinctrl/pinctrl-falcon.c

## Purpose
This file implements the Lantiq Falcon pinctrl driver. It describes Falcon pad mux alternatives, pin groups, pin functions, and pin configuration registers, then delegates most generic pinctrl registration behavior to the Lantiq pinctrl support layer.

## Important APIs and Data Structures
The hardware register layout is represented by offsets such as `LTQ_PADC_MUX()`, `LTQ_PADC_PUEN`, `LTQ_PADC_PDEN`, `LTQ_PADC_SRC`, `LTQ_PADC_DCC`, and `LTQ_PADC_AVAIL`. Pins are organized as five ports of 32 pins using `PORT()` and `PORT_PIN()`.

`falcon_pads` is the dynamically populated pin descriptor array and `pad_count` tracks the number of available pads per bank. `falcon_mfp` maps individual GPIO pins to up to four mux alternatives using the `MFP_FALCON` macro. `falcon_grps` maps named groups to mux functions and pin arrays with `GRP_MUX`. `falcon_funcs` exposes the function names and associated group lists to the pinctrl core.

Pin configuration is exposed through Lantiq-specific packed parameters: `LTQ_PINCONF_PARAM_DRIVE_CURRENT`, `LTQ_PINCONF_PARAM_SLEW_RATE`, and `LTQ_PINCONF_PARAM_PULL`. `falcon_cfg_params` maps corresponding device-tree property names to these internal parameters.

## Control Flow
`pinctrl_falcon_init()` registers a platform driver at `core_initcall_sync()` time. `pinctrl_falcon_probe()` scans all available `lantiq,pad-falcon` nodes, reads their `lantiq,bank` property, maps their resources, obtains and enables their clocks, reads `LTQ_PADC_AVAIL`, and creates pin descriptors with `lantiq_load_pin_desc()`.

After all pad banks are discovered, probe fills `falcon_pctrl_desc` with the device name and total pin count, attaches the static MFP, group, and function tables to `falcon_info`, and calls `ltq_pinctrl_register()`.

Mux application is performed by `falcon_mux_apply()`, which locates the port from the selected MFP pin and writes the mux value to the per-pin mux register. Pin configuration reads through `falcon_pinconf_get()`, which checks the pull, drive-current, and slew-rate bits for a pin's port. `falcon_pinconf_set()` selects the appropriate register for each packed config and writes the bit for the pin.

## Dependencies
This driver depends on OF platform discovery, OF address translation, platform devices, GPIO/pinctrl core APIs, Lantiq SoC MMIO helpers, clocks, and the local Lantiq pinctrl framework exposed through `pinctrl-lantiq.h`. It expects child pad nodes with compatible `lantiq,pad-falcon`, valid bank IDs, resources, and clocks.

## Integration Points
The top-level compatible is `lantiq,pinctrl-falcon`. Pad-bank resources are discovered from separate `lantiq,pad-falcon` nodes. GPIO integration is exposed by `pinctrl_falcon_get_range_size()` and `pinctrl_falcon_add_gpio_range()`, which let other Falcon GPIO code size and register pinctrl GPIO ranges.

Device tree pin configuration uses the Lantiq property names `lantiq,pull`, `lantiq,drive-current`, and `lantiq,slew-rate`. Mux integration is through the static groups such as `mdio`, `spi`, `i2c`, `slic`, `pcm`, and `asc0`/`asc1`.

## Risks
Bank discovery is permissive: unavailable nodes, invalid bank IDs, missing resources, and missing platform devices are skipped, so partial hardware descriptions can still lead to registration with fewer pins than expected. Pin names are allocated with `kasprintf()` in `lantiq_load_pin_desc()` and are not explicitly freed in this file.

`falcon_pinconf_set()` writes a single pin bit to the selected configuration register and then verifies the bit reads back. That is correct only if these pad registers use write-one semantics or tolerate full-register writes of one bit; if they are ordinary read/write bitfields, other pin settings in the same register could be cleared. Pull configuration also selects either pull-down or pull-up based on the argument but does not explicitly clear the opposite pull register.

The driver relies on static pin/function tables matching hardware mux encodings. Incorrect MFP alternatives or group pin arrays can select a valid mux number on the wrong pad.

## Test and Build Signals
Build coverage should include the Lantiq pinctrl framework and this Falcon platform driver. Probe success is indicated by debug messages reporting discovered pad banks and an `Init done` info message after `ltq_pinctrl_register()`.

Runtime validation should cover at least one pin in each discovered bank, muxing for multi-pin groups like `mdio`, `spi`, and `i2c`, and pinconf get/set for pull, drive-current, and slew-rate. GPIO range tests should verify `pinctrl_falcon_get_range_size()` reflects `LTQ_PADC_AVAIL` and that `pinctrl_falcon_add_gpio_range()` registers against the initialized controller.
