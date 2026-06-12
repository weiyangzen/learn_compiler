# Research: sources/linux/drivers/soc/tegra/fuse/fuse-tegra.c

## Purpose

This file is the common Tegra fuse driver. It owns the global `tegra_sku_info` instance, performs early fuse/APBMISC initialization, binds the platform driver, exposes fuses through NVMEM, and registers SoC identity attributes. It bridges very early boot code that needs raw fuse values with the later platform-device lifetime where clocks, resets, runtime PM, and NVMEM are available.

## Important APIs/data structures

- `struct tegra_sku_info tegra_sku_info`: exported SoC SKU, revision, process, speedo, and platform information populated during early init.
- `static struct tegra_fuse *fuse`: singleton fuse context shared by early init, NVMEM, and exported read helpers.
- `tegra_fuse_match[]`: device-tree compatible table mapping Tegra fuse nodes to `struct tegra_fuse_soc` descriptors from SoC-specific files.
- `tegra_fuse_read()`: NVMEM provider `reg_read` callback that reads 32-bit fuse words through `fuse->read`.
- `tegra_fuse_probe()`: platform-driver probe that remaps the fuse aperture, initializes runtime PM/reset/NVMEM, and takes over from early mapping.
- `tegra_fuse_read_spare()`, `tegra_fuse_read_early()`, and `tegra_fuse_readl()`: early and exported read entry points.
- `tegra_soc_device_register()`: creates the Linux SoC device with family, revision, SoC ID, and optional custom sysfs attributes.

## Control flow

Early boot starts in `tegra_init_fuse()`, which initializes APBMISC, locates the fuse node or legacy Tegra ARM address, enables the fuse clock through CAR registers if available, maps the fuse registers, calls the SoC descriptor's `init()` hook, prints SKU information, and registers NVMEM cell lookups. The SoC `init()` hook sets early/runtime read callbacks and populates `tegra_sku_info`.

Later, `tegra_fuse_probe()` takes ownership of the platform device resources. It stores the early base address for cleanup, maps the real platform resource, handles ACPI-only SoC selection for newer chips, gets the fuse clock, enables runtime PM, invokes any SoC-specific `probe()` hook, registers a read-only OTP NVMEM device, gets the fuse reset, runtime-resumes long enough to reset the block, then unmaps the early mapping.

Runtime PM callbacks gate the fuse clock. System sleep either keeps the clock on for SoCs that need RAM re-repair support or delegates to runtime PM force suspend/resume. On ARM64, `tegra_init_soc()` registers the SoC bus device after the fuse node exists.

## Dependencies

The file depends on Linux platform driver, OF/ACPI matching, NVMEM provider/consumer lookup APIs, reset, clock, runtime PM, `soc_device_register()`, and Tegra common/fuse public headers. It calls APBMISC helpers from `tegra-apbmisc.c` and SoC descriptors declared in `fuse.h`.

## Integration points

Consumers read fuses either through NVMEM cells/lookups, `tegra_fuse_readl()`, or early helpers used by speedo/revision setup. The SoC bus receives revision and platform attributes from `tegra_soc_device_register()`. ACPI boot for Tegra194/234/241 depends on `tegra_acpi_init_apbmisc()` plus chip ID dispatch. Device-tree boot depends on `nvidia,*-efuse` compatibles and optional CAR node clock enabling during early init.

## Risks

The singleton `fuse` object means ordering is critical: users of `tegra_fuse_readl()` must handle `-EPROBE_DEFER` until probe finishes and the clock/read callbacks are valid. Early mapping and later devm mapping overlap temporarily; failing to restore or unmap correctly could leave invalid state. ACPI mode only supports selected newer SoCs. The NVMEM read callback assumes word-aligned 32-bit reads. Incorrect `clk_suspend_on` values can break RAM re-repair or suspend clock behavior.

## Test/build signals

Build coverage is controlled by Tegra architecture Kconfig symbols that include matching SoC descriptors. Useful runtime signals include `Tegra Revision: ... SKU: ...` boot log, successful `fuse` NVMEM registration, populated `/sys/devices/soc0` identity fields, and absence of `failed to get FUSE clock`, `failed to reset FUSE`, or `failed to add FUSE lookups` messages. NVMEM consumers such as thermal, XUSB, SATA, and GPU drivers provide integration validation when their calibration cells resolve.
