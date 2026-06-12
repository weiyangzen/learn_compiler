# Research: sources/linux/drivers/clk/clk-gemini.c

## Purpose
Implements the Cortina Gemini SoC clock controller and companion reset controller. It splits initialization into an early DT-declared provider for base clocks and a built-in platform driver that later registers derived, gated, and PCI-specific clocks plus reset control.

## Important APIs/data structures
- `struct gemini_gate_data`: static description of leaf gate clocks.
- `struct clk_gemini_pci`: custom clock object for the PCI clock with rate and gate control through `regmap`.
- `struct gemini_reset`: reset-controller wrapper for the system controller reset register.
- `gemini_clk_data`: global `clk_hw_onecell_data` shared between early init and probe.
- Exported integration objects:
  `gemini_pci_clk_ops`, `gemini_reset_ops`, `gemini_clk_driver`, `CLK_OF_DECLARE_DRIVER(gemini_cc, ...)`.

## Control flow
- `gemini_cc_init()` runs early from DT.
  It allocates the onecell array, pre-fills entries with `-EPROBE_DEFER`, reads strap/status bits through the syscon regmap, derives `xtal`, `vco`, `ahb`, and `apb`, and registers the DT provider.
- Later, `gemini_clk_probe()` maps MMIO, obtains the shared syscon regmap, registers the reset controller, then populates remaining clock slots:
  `rtc`, `cpu`, `secdiv`, leaf gates, `tvcdiv`, PCI clock, and UART clock.
- The custom PCI clock uses:
  `gemini_pci_recalc_rate()` to read 33/66 MHz mode,
  `gemini_pci_determine_rate()` to clamp requests,
  `gemini_pci_set_rate()` to flip `PCI_CLK_66MHZ`,
  and gate operations through `PCI_CLKRUN_EN`.
- Reset handling is self-deasserting:
  `gemini_reset()` writes the target bit plus CPU1, while assert/deassert are effectively no-ops and status reads back the soft reset register.

## Dependencies
- Common clock framework fixed-rate/fixed-factor/gate helpers.
- `syscon`/`regmap` access to Gemini system-controller registers.
- Reset-controller framework.
- Device tree clock and reset binding IDs from `dt-bindings`.

## Integration points
- Early DT consumers can resolve `ahb`/`apb` before the platform driver probes.
- Later probe fills deferred entries in the same `gemini_clk_data` array, so downstream consumers see one logical provider.
- Reset lines are surfaced through the reset-controller framework from the same syscon node.
- Gate clocks reuse the generic helper from `clk-gate.c` with `CLK_GATE_SET_TO_DISABLE`.

## Risks
- Several clocks are marked with explicit uncertainty in comments:
  TVC divider behavior, PCI parentage, and UART parentage are partly undocumented.
- Probe assumes the early `gemini_clk_data` global already exists; incorrect init ordering would strand later registrations.
- Error handling after individual fixed-rate/fixed-factor registrations is light, so partial provider population is possible.
- The security clock parent comment says APB behavior, but the code registers `secdiv` from `ahb`; any consumer assumptions need to follow the code path.

## Test/build signals
- Built in via `builtin_platform_driver` plus `CLK_OF_DECLARE_DRIVER`, indicating boot-critical usage.
- No dedicated tests in this file set; confidence comes from straightforward fixed clock registration and reuse of common helper clocks.
