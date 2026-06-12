# Research: sources/linux/drivers/pinctrl/sophgo/pinctrl-sg2042.h

## Purpose

This header defines the shared table format and flags for SG2042-style Sophgo pinctrl drivers. It is used by SG2042/SG2044 data files and the shared SG2042 ops implementation.

## Important APIs/Data Structures

`struct sg2042_pin` embeds `struct sophgo_pin` and adds a 16-bit register offset. `sophgo_to_sg2042_pin` recovers the containing object from the generic Sophgo pin. `SG2042_GENERAL_PIN` initializes rows. Flags include `PIN_FLAG_WRITE_HIGH` for upper-halfword access, `PIN_FLAG_ONLY_ONE_PULL` for compact pull encoding, `PIN_FLAG_NO_PINMUX`, `PIN_FLAG_NO_OEX_EN`, and `PIN_FLAG_IS_ETH`. The header declares exported operation tables: `sg2042_pctrl_ops`, `sg2042_pmx_ops`, `sg2042_pconf_ops`, and `sg2042_cfg_ops`.

## Control Flow

The header has no runtime logic. At runtime, common Sophgo code sees the embedded `struct sophgo_pin`; SG2042 ops cast back to `struct sg2042_pin` to locate the control register and interpret flags. Data files place these objects into `sophgo_pinctrl_data.pindata` with `pinsize = sizeof(struct sg2042_pin)`.

## Dependencies

It depends on Linux pinctrl/pinconf declarations and `pinctrl-sophgo.h`. Its flags are interpreted by `pinctrl-sg2042-ops.c`, and its macro is consumed by SG2042 and SG2044 table files.

## Integration Points

The header is the ABI between table-only SoC files and the shared SG2042 operation code. It also indirectly constrains DT behavior because table flags decide whether a DT mux value is ignored, which register half is written, and how generic pinconf pulls are encoded.

## Risks

Flag misuse is the main risk. A wrong `PIN_FLAG_WRITE_HIGH` changes which half of a 32-bit register is read/written; wrong pull flags change bias semantics; wrong no-mux or no-output-enable flags change visible pinmux/pinconf behavior. The generic Sophgo lookup requires table arrays to be sorted by pin ID despite this header not enforcing it.

## Test/Build Signals

Build signals include successful compilation of all users and exported declarations matching the ops file. Runtime signals include debugfs output and register writes demonstrating correct behavior for each flag class.
