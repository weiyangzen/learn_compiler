# Research: sources/linux/drivers/platform/mips/Kconfig

## Purpose
`Kconfig` defines the configuration menu for MIPS platform-specific drivers. It gates all MIPS platform device options behind a top-level menu and declares Loongson hardware monitor, RS780E ACPI controller, and LS2K reset controller options.

## Important APIs and Data Structures
- `menuconfig MIPS_PLATFORM_DEVICES` is a boolean menu enabled by default when `MIPS` is selected.
- `config CPU_HWMON` enables the Loongson-3 CPU hardware monitor driver, depends on `MACH_LOONGSON64`, selects `HWMON`, and defaults to enabled.
- `config RS780E_ACPI` enables the Loongson RS780E PCH ACPI controller driver and depends on `MACH_LOONGSON64 || COMPILE_TEST`.
- `config LS2K_RESET` enables the Loongson-2K1000 reset controller driver and depends on `MACH_LOONGSON64 || COMPILE_TEST`.

## Control Flow
- Kconfig evaluation first checks `MIPS_PLATFORM_DEVICES`; if it is disabled, the nested driver options are skipped and unavailable.
- Individual options then contribute object selections consumed by the local Makefile.
- `CPU_HWMON` additionally selects the generic hwmon subsystem when enabled.

## Dependencies
- Depends on the global `MIPS` architecture symbol for the menu.
- Driver options depend on Loongson machine support or compile-test coverage as declared.
- Integrates with the local `Makefile` through `CONFIG_CPU_HWMON`, `CONFIG_RS780E_ACPI`, and `CONFIG_LS2K_RESET`.

## Integration Points
- Appears under the kernel configuration interface as "MIPS Platform Specific Device Drivers".
- Controls whether `cpu_hwmon.o`, `rs780e-acpi.o`, and `ls2k-reset.o` can be built.
- The `select HWMON` line ensures the hardware-monitor framework is available for the Loongson CPU temperature driver.

## Risks
- `CPU_HWMON` lacks `COMPILE_TEST`, so generic build coverage is narrower than the other two drivers.
- The top-level menu defaults to enabled, but disabling it hides all nested options and can surprise users expecting per-driver defaults.
- Kconfig dependency changes must stay aligned with actual driver architecture assumptions.

## Test and Build Signals
- Configuration tests should verify option visibility under MIPS, hidden state outside MIPS, and `COMPILE_TEST` visibility for RS780E and LS2K reset.
- Build tests should confirm the selected object files match the local Makefile.
- `CPU_HWMON=y` should imply `HWMON=y`.
