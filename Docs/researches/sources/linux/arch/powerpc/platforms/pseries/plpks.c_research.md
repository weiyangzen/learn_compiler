# Research: sources/linux/arch/powerpc/platforms/pseries/plpks.c

## Purpose
This file is the core POWER LPAR Platform KeyStore implementation. It discovers PLPKS capabilities, generates or restores the OS password, exposes getters for configuration, performs object read/write/remove and signed-update operations, supports object wrapping/unwrapping, and preserves the password across kexec via the device tree.

## Important APIs/Data Structures
- Global config state: version, object-size limits, used/total space, supported policies, wrapping features, and the cached OS password.
- `struct plpks_auth` and `struct label`: packed request structures passed to hypervisor hcalls.
- Core mutators: `plpks_write_var()`, `plpks_remove_var()`, `plpks_signed_update_var()`, `plpks_gen_wrapping_key()`, `plpks_wrap_object()`, and `plpks_unwrap_object()`.
- Core readers and setup helpers: `_plpks_get_config()`, `plpks_read_os_var()`, `plpks_read_fw_var()`, `plpks_read_bootloader_var()`, `plpks_gen_password()`, `plpks_populate_fdt()`, and `plpks_early_init_devtree()`.

## Control Flow
The early boot path may recover a password from `/chosen/ibm,plpks-pw` and then scrub that property from the FDT. Later, `pseries_plpks_init()` checks `FW_FEATURE_PLPKS`, reads the PLPKS config with `H_PKS_GET_CONFIG`, validates firmware-reported limits, and generates an OS password with `H_PKS_GEN_PASSWORD` unless one was restored. Runtime operations build auth and label descriptors, issue the relevant `H_PKS_*` hypercalls, retry busy conditions for long-running signed updates and wrapping operations, confirm flush completion with `H_PKS_CONFIRM_OBJECT_FLUSHED`, and translate hypervisor status codes with `pseries_status_to_err()`.

## Dependencies
It depends on pseries hypercall wrappers, firmware feature discovery, libfdt/of_fdt support for password carryover, memblock for early allocations, and the public PLPKS ABI from `asm/plpks.h`. Several exported symbols are consumed by the sysfs, secure-variable, and SED glue files in this directory.

## Integration Points
This file is the central provider for all other PLPKS integrations: `plpks-secvar.c` uses signed updates and OS-variable reads, `plpks-sysfs.c` uses config getters, `plpks_sed_ops.c` uses object storage helpers, and kexec plumbing uses the FDT password helpers. Exported wrapping APIs also allow external users of PLPKS-wrapped objects.

## Risks
The code manages sensitive material and low-level packed hypervisor structures, so alignment, page-boundary, and endian assumptions are deliberate and security-relevant. Many operations depend on a persistent password that cannot be cleared without reboot; incorrect FDT handoff can strand later kernels. Large-object and wrapping behavior is version-sensitive, so validation logic against firmware-reported sizes is critical. Busy-loop handling is necessary for correctness but can extend latency significantly.

## Test/Build Signals
Build signals include the pseries arch initcall and multiple `EXPORT_SYMBOL_GPL` exports. Runtime signals include config-validation errors, password-generation warnings, and operation-specific failures logged with `pr_err()` or `pr_warn()`. There are no local tests; effective validation requires PLPKS-capable firmware, successful init logging, and end-to-end exercise of reads, writes, signed updates, and optional wrapping flows.
