# Research: sources/linux/drivers/pinctrl/freescale/pinctrl-imx.c

## Purpose

This is the shared NXP/Freescale i.MX MMIO pinctrl core used by many SoC-specific i.MX table files. It parses i.MX `fsl,pins` or generic `pinmux` DT data, registers pin groups/functions, applies mux modes, applies pad configuration, handles select-input registers, and provides PM default/sleep transitions.

## Important APIs/Data Structures

The main exported API is `imx_pinctrl_probe()`, with exported `imx_pmx_ops` and `imx_pinctrl_pm_ops`. Important helpers include `imx_dt_node_to_map()`, `imx_pmx_set_one_pin_mmio()`, `imx_pmx_set()`, `imx_pinconf_get_mmio()`, `imx_pinconf_set_mmio()`, `imx_pinctrl_parse_pin_mmio()`, `imx_pinctrl_parse_groups()`, `imx_pinctrl_parse_functions()`, and `imx_pinctrl_probe_dt()`.

It uses `struct imx_pinctrl`, `struct imx_pinctrl_soc_info`, `struct imx_pin`, and `struct imx_pin_reg` from `pinctrl-imx.h`.

## Control Flow

Probe validates SoC info, optionally attaches a syscon GPR regmap, allocates runtime state and per-pin register metadata, maps MMIO resources, optionally maps an input-select region, builds a dynamic `pinctrl_desc`, registers and initializes the controller, parses DT functions/groups, then calls `pinctrl_enable()`.

During DT parsing, child nodes become functions and groups. Group parsing decodes each pin entry into mux register, config register, input-select register/value, mux mode, and config. State mapping creates one mux map plus per-pin config maps unless pad config is explicitly suppressed. Runtime mux selection writes mux registers and select-input registers; pinconf reads/writes pad registers.

## Dependencies

The file depends on OF, platform devices, I/O memory mapping, optional syscon/regmap, generic pinctrl groups/functions, pinmux, pinconf, and private core helpers. SCU-specific hooks are declared in the header but MMIO flow is implemented here.

## Integration Points

SoC files such as `pinctrl-imx25.c` and `pinctrl-imx35.c` pass static pin descriptors into `imx_pinctrl_probe()`. Device tree supplies functions and groups. The generic pinctrl core calls this driver's pctl, mux, and config ops when consumers select states.

## Risks

The parser derives pin IDs from register offsets, so bad DT cells can index the wrong pin or overflow expected tables. `SHARE_MUX_CONF_REG`, `ZERO_OFFSET_VALID`, and select-input quirks alter decoding and must match each SoC. The file directly inserts groups into the private radix tree with a FIXME instead of using the generic add helper. Failure handling in DT parsing does not deeply validate every child parse return.

## Test/Build Signals

Build signals include `CONFIG_PINCTRL_IMX`, `CONFIG_OF`, `CONFIG_PINCONF`, `CONFIG_GENERIC_PINCTRL_GROUPS`, `CONFIG_GENERIC_PINMUX_FUNCTIONS`, and `CONFIG_REGMAP`. Runtime signals are probe success, debug log writes for mux/config/select-input registers, correct pin groups/functions in debugfs, and default/sleep state selection through `imx_pinctrl_pm_ops`.
