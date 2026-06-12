# Research: sources/linux/drivers/pinctrl/renesas/Makefile

## Purpose

This Makefile maps Renesas pinctrl Kconfig symbols to object files. It builds the common SH PFC framework, optional GPIO support, individual PFC SoC data files, and newer standalone Renesas pinctrl drivers.

## Important APIs and Data Structures

The primary build interfaces are `obj-$(CONFIG_...)` assignments:

- `CONFIG_PINCTRL_SH_PFC` builds `core.o` and `pinctrl.o`.
- `CONFIG_PINCTRL_SH_PFC_GPIO` builds `gpio.o`.
- `CONFIG_PINCTRL_PFC_EMEV2` builds `pfc-emev2.o`.
- Multiple RZ-family symbols build standalone drivers such as `pinctrl-rzg2l.o`, `pinctrl-rzn1.o`, `pinctrl-rzt2h.o`, and `pinctrl-rzv2m.o`.

Several RZ/G and R-Car derivatives intentionally reuse another SoC object's source file, for example `CONFIG_PINCTRL_PFC_R8A7742 += pfc-r8a7790.o` and `CONFIG_PINCTRL_PFC_R8A774A1 += pfc-r8a7796.o`.

## Control Flow

Kbuild expands the enabled `obj-y` entries from the selected Kconfig symbols. For the common SH PFC stack, enabling `PINCTRL_SH_PFC` pulls in both the common platform driver in `core.o` and the pinctrl binding implementation in `pinctrl.o`; enabling `PINCTRL_SH_PFC_GPIO` adds `gpio.o`.

When `CONFIG_COMPILE_TEST=y`, the Makefile appends architecture-specific include paths to selected SuperH PFC objects so they can find CPU header definitions outside native SuperH builds.

## Dependencies

This Makefile depends directly on symbols defined in `Kconfig`. The compile-test `CFLAGS_pfc-*.o` paths depend on SuperH CPU headers under `arch/sh/include/cpu-sh2a`, `cpu-sh3`, and `cpu-sh4`.

The object list also depends on symbol names in `core.c`: an enabled SoC object must provide the `*_pinmux_info` object referenced by the corresponding guarded OF or platform ID entry.

## Integration Points

The Makefile is the build bridge between Kconfig selection and the common Renesas PFC driver. `pfc-emev2.o` integrates with `core.o` by exporting `emev2_pinmux_info`, which is referenced by the `renesas,pfc-emev2` OF match entry when `CONFIG_PINCTRL_PFC_EMEV2` is enabled.

The RZ standalone drivers integrate separately through their own platform-driver implementations rather than through `core.o`.

## Risks

Object reuse across related SoCs is compact but easy to break if one Kconfig symbol expects a distinct exported info symbol that the reused object does not provide. Missing compile-test include paths for SuperH sources can cause non-native builds to fail even if native builds pass.

The common `core.o pinctrl.o` pairing is important: building only a SoC table object without `PINCTRL_SH_PFC` would leave the platform driver and shared pinctrl operations unavailable.

## Test and Build Signals

Useful build checks include `make drivers/pinctrl/renesas/` under representative configs: common PFC only, PFC with GPIO, EMMA Mobile EV2, SuperH compile-test, and RZ standalone drivers. Link-time undefined references to `*_pinmux_info` or missing CPU headers are strong signals of Kconfig/Makefile mismatch.
