# Research: sources/linux/drivers/gpu/drm/radeon/Makefile

## Purpose
This Makefile defines the Radeon DRM driver object list, generated register-safe headers, and conditional feature objects.

## Important APIs/data structures
- `hostprogs := mkregtable` builds the host-side register table generator.
- `targets` lists generated `*_reg_safe.h` files.
- The pattern rule builds generated headers from `reg_srcs/%` using `mkregtable`.
- `radeon-y` starts with `radeon_drv.o` and accumulates a large set of KMS, ASIC, memory, command, power, display, video, DMA, UVD, VCE, VM, audio, and PRIME objects.
- Conditional additions include `radeon_mn.o`, `radeon_fbdev.o`, `radeon_atpx_handler.o`, and `radeon_acpi.o`.

## Control flow
Kbuild first generates register-safe headers needed by selected ASIC objects, then links all `radeon-y` objects into `radeon.o` when `CONFIG_DRM_RADEON` is enabled. Conditional object additions follow kernel configuration symbols.

## Dependencies
The file depends on the `mkregtable` host program, `reg_srcs` inputs, and source objects named in `radeon-y`. It also depends on Kconfig selections for MMU notifier, fbdev emulation, VGA switcheroo, and ACPI.

## Integration points
This Makefile is the build integration point for the Radeon driver. The listed generated headers are direct prerequisites for specific ASIC object files such as `r100.o`, `r200.o`, `rv515.o`, and command submission files.

## Risks
The object list is broad and order-sensitive only through symbol resolution at final link. Missing generated-header dependencies would cause parallel build races. Adding a new ASIC path requires both object inclusion and generated-register dependency updates if applicable.

## Test/build signals
Successful build should show `MKREG` generation for required safe headers and a final `radeon.o` link. Matrix builds should cover conditional objects for MMU notifier, fbdev emulation, switcheroo, and ACPI.
