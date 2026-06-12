# Research: sources/linux/sound/soc/amd/acp/acp3x-es83xx/acp3x-es83xx.c

## Purpose
This file adds ES8336/ES8316 machine-driver support for ACP3x legacy systems through the `acp_mach_ops` extension path. It handles DMI-gated board support, ES83XX codec link setup, widgets/routes, GPIO-controlled speaker/headphone power, mic routing, jack handling, and suspend/resume jack management.

## Important APIs/Data Structures
`struct acp3x_es83xx_private` stores quirk bits, codec pointers, GPIO descriptors, ACPI GPIO mappings, and dynamically built mic routes. `acp3x_es83xx_init_ops()` is the exported hook initializer for common machine code. Important callbacks are `acp3x_es83xx_probe()`, `acp3x_es83xx_configure_link()`, `acp3x_es83xx_configure_widgets()`, `acp3x_es83xx_init()`, suspend/resume hooks, and DAPM power-event callbacks.

## Control Flow
The probe hook checks a DMI table before allowing card registration, finds the ACPI codec device, gets the physical codec device, allocates private data, and records quirk flags. Link configuration supplies the ES83XX codec component, init callback, ops, and I2S DAI format. Runtime init creates the headset jack, sets codec jack detection, installs ACPI GPIO mappings, obtains speaker/headphone GPIOs, configures mic routes based on DMIC quirk, and adds those routes to DAPM. Startup selects 12.288 MHz or 48 MHz MCLK and constrains channels.

## Dependencies
It depends on ASoC, ACPI, DMI, GPIO consumer APIs, Linux input, `acp-mach.h`, and its local header.

## Integration Points
`acp-mach-common.c` calls the configured `acp_mach_ops` when `hs_codec_id == ES83XX`. ACPI matching in `amd-acpi-mach.c` selects `.drv_name = "acp3x-es83xx"` for `ESSX8336`, and the DMI table determines which physical systems are accepted.

## Risks
Systems with ES83XX in ACPI but absent from the DMI table are rejected. GPIO mapping assumes CRS indexes 0 and 1. Jack detection is intentionally disabled during suspend to force codec suspend, so regressions here can affect power management and plugged-headphone behavior.

## Test/Build Signals
Build requires ES83XX ops declaration and common machine structures. Runtime signals include DMI match logs, successful codec physical-node discovery, GPIO acquisition, headset jack events, correct speaker/headphone GPIO toggling, and no probe deferral loops.
