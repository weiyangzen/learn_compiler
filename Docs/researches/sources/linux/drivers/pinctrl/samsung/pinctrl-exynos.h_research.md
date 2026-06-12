# Research: sources/linux/drivers/pinctrl/samsung/pinctrl-exynos.h

## Purpose

This header defines Exynos-specific constants, bank-description macros, wakeup-interrupt helper data structures, and function prototypes shared by the Exynos Samsung pinctrl data files and the Exynos EINT implementation.

## Important APIs/Data Structures

- Register-offset constants cover GPIO EINT, wakeup EINT, service-register, Exynos7, ExynosAuto, and GS101 filter layouts, including `EXYNOS_GPIO_ECON_OFFSET`, `EXYNOS_WKUP_EMASK_OFFSET`, `EXYNOS7_WKUP_EPEND_OFFSET`, `EXYNOS_SVC_OFFSET`, and `EXYNOSAUTO_SVC_OFFSET`.
- Trigger and field constants include `EXYNOS_EINT_LEVEL_LOW`, `EXYNOS_EINT_EDGE_BOTH`, `EXYNOS_EINT_CON_MASK`, `EXYNOS_EINT_CON_LEN`, `EXYNOS_FLTCON_EN`, and `EXYNOS_FLTCON_DIGITAL`.
- Bank macros such as `EXYNOS_PIN_BANK_EINTN`, `EXYNOS_PIN_BANK_EINTG`, `EXYNOS_PIN_BANK_EINTW`, `EXYNOS5433_PIN_BANK_EINTW_EXT`, `EXYNOS850_PIN_BANK_EINTG`, `EXYNOSV920_PIN_BANK_EINTW`, `GS101_PIN_BANK_EINTG`, and `ARTPEC_PIN_BANK_EINTG` initialize `struct samsung_pin_bank_data` entries with SoC-specific bank types and EINT metadata.
- `struct exynos_weint_data` describes one direct wakeup interrupt handler binding, while `struct exynos_muxed_weint_data` stores the banks behind a muxed wakeup interrupt.
- Prototypes expose Exynos EINT init, suspend/resume, GS101/ExynosAutoV920 variants, and retention initialization to SoC data files.

## Control Flow

- SoC description files include this header and use its macros to build static `samsung_pin_bank_data` arrays.
- The common Samsung driver copies those bank descriptors into runtime banks during probe.
- The Exynos EINT implementation consumes the constants and per-bank fields initialized by the macros to program interrupt configuration, mask, pending, service, and filter registers.
- Wakeup interrupt initialization allocates the helper structures declared here and attaches them to chained IRQ handlers.

## Dependencies

- Depends on `pinctrl-samsung.h` types such as `struct samsung_pin_bank_data`, `struct samsung_pin_bank`, `struct samsung_pinctrl_drv_data`, and `struct samsung_retention_data`; the header is intended to be included after or alongside that common header.
- References bank-type symbols defined in the ARM and ARM64 Exynos data files, such as `bank_type_off`, `exynos850_bank_type_alive`, and `artpec_bank_type_off`.
- Consumed by `pinctrl-exynos.c`, `pinctrl-exynos-arm.c`, and `pinctrl-exynos-arm64.c`.

## Integration Points

- The macros are the contract between hardware-description tables and the generic Samsung probe path: they fill register offsets, pin counts, EINT type, and optional resource index fields.
- The prototypes are wired into `struct samsung_pin_ctrl` entries so the common driver can invoke Exynos-specific EINT and PM logic without knowing SoC details.
- Service-register helpers such as `EXYNOS_SVC_GROUP()` integrate with the GPIO EINT demux path in `pinctrl-exynos.c`.
- Filter bit definitions integrate with GS101 suspend/resume filter selection for wakeup EINT glitch handling.

## Risks

- Macro initializers hide many fields; adding a new SoC variant with the wrong macro can select an incompatible bank type or EINT register model.
- Some macros initialize explicit EINT offsets while older macros use a shared offset. The EINT implementation branches on those fields, so zero and nonzero values have semantic meaning.
- The header references bank-type symbols by name; renaming or changing visibility in the data files can break compile-time linkage.
- The `EXYNOS_EINT_NR_WKUP_EINT` macro has no value in this file, so any attempted use as a numeric constant would be a compile error.

## Test/Build Signals

- Build signal: all Exynos Samsung pinctrl objects using these macros must compile with the bank-type symbols in scope.
- Static review signal: each bank macro should match the register layout of the target controller family, especially for ExynosAutoV920 and GS101.
- Runtime signal: EINT setup should program trigger, mask, pending, and filter registers at the offsets encoded by these macros.
- PM signal: wakeup banks described here should participate in wake-mask setup and preserve/restore behavior through the exported suspend/resume callbacks.
