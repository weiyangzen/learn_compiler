# Research: sources/linux/drivers/clk/clk-palmas.c

## Purpose
This driver exposes Palmas-family 32.768 kHz PMIC clock outputs as common-clock providers and manages their enable, disable, and optional external sleep-control wiring. It abstracts two concrete outputs, `clk32kg` and `clk32kgaudio`, which are fixed-rate but software-gated.

## Important APIs/Data Structures
`struct palmas_clk32k_desc` describes per-clock registers, enable bits, sleep bits, requestor IDs, and startup delay. `struct palmas_clock_info` carries runtime PMIC state, the selected descriptor, and any external control-pin choice. Clock operations are implemented in `palmas_clks_prepare()`, `palmas_clks_unprepare()`, `palmas_clks_is_prepared()`, and `palmas_clks_recalc_rate()`, all backed by `palmas_read()` and `palmas_update_bits()`.

## Control Flow
`palmas_clks_probe()` gets match data from the child platform device, allocates one `palmas_clock_info`, parses the optional `ti,external-sleep-control` property, registers the clock hardware, runs `palmas_clks_init_configure()`, and finally adds the OF provider. Initialization first clears sleep-mode gating and then, when external control is requested, prepares the clock and programs Palmas external control routing. Runtime enable toggles the PMIC resource register and optionally delays for 200 microseconds after enabling.

## Dependencies
The file depends on the Palmas MFD core, its register access helpers, the platform bus child created by the MFD, and OF match data to distinguish `clk32kg` from `clk32kgaudio`. It also uses udelay-based settle timing.

## Integration Points
The clock block is consumed as a child node under the Palmas PMIC device tree, with compatible strings `ti,palmas-clk32kg` or `ti,palmas-clk32kgaudio`. Other kernel consumers see a normal OF clock provider and can enable or query the clock through the common clock framework.

## Risks
The external-control path deliberately refuses to disable the clock in `unprepare()`, because hardware control has been delegated to a pin; that is correct but can surprise users expecting symmetric software control. Startup correctness also depends on PMIC register semantics and the configured external requestor IDs. The probe returns `1` instead of a standard negative errno when match data is missing, which is unusual and can obscure failure cause.

## Test/Build Signals
This is a standard `module_platform_driver()` with OF match coverage for both supported outputs. Runtime signals are device-error logs on register read/write failures and provider-registration errors. There are no in-file tests, so validation is successful probe plus observed 32.768 kHz behavior and correct external-sleep interaction on hardware.
