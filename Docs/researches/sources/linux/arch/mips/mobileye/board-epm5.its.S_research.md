# Research: sources/linux/arch/mips/mobileye/board-epm5.its.S

## Purpose
Provides a FIT-image fragment that adds the Mobileye EPM5 board device tree and a matching configuration entry.

## Important APIs/data structures
- Defines an `images` node containing `fdt-mobileye-epm5` with `data = /incbin/("boot/dts/mobileye/eyeq5-epm5.dtb")`.
- Defines a `configurations` node with `conf-1` that binds `kernel = "kernel"` and `fdt = "fdt-mobileye-epm5"`.
- Uses `type = "flat_dt"`, `arch = "mips"`, `compression = "none"`, and a `sha1` hash block.

## Control flow
At image-generation time the preprocessed ITS text is merged into the broader FIT description. The fragment contributes one DT payload and one board-specific boot configuration pointing at the generic kernel image.

## Dependencies
Depends on the generated DTB at `boot/dts/mobileye/eyeq5-epm5.dtb` and on the surrounding FIT template supplying the `"kernel"` image node.

## Integration points
This fragment is logically paired with `vmlinux.its.S` and is enabled by the `FIT_IMAGE_FDT_EPM5` Kconfig option. U-Boot FIT loading is explicitly mentioned in the Kconfig help.

## Risks
The fragment assumes the kernel image node name and DTB path stay stable. FIT-image breakage would surface late in boot packaging or on the bootloader side rather than in normal compilation.

## Test/build signals
The `incbin` path and hash block are the key build signals. Validation requires building the FIT image and booting or inspecting it with FIT-aware tooling.
