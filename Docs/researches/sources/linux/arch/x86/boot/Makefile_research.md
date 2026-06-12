# Research: sources/linux/arch/x86/boot/Makefile

## Purpose
This Makefile builds the x86 real-mode setup portion of the boot image and combines it with the compressed kernel payload to produce `arch/x86/boot/bzImage` and several legacy boot media images.

## Important APIs/Data Structures
- `setup-y` is the primary object list for the real-mode/setup binary.
- `subdir- := compressed` delegates the compressed-kernel build to the sibling directory.
- Generated artifacts include `cpustr.h`, `zoffset.h`, `setup.elf`, `setup.bin`, `vmlinux.bin`, `bzImage`, `mtools.conf`, and optional disk/ISO images.
- Custom commands `cmd_cpustr`, `cmd_image`, `cmd_zoffset`, and `cmd_genimage` are the key build-time APIs.

## Control Flow
- The file declares the real-mode object list, optionally adding `apm.o` when `CONFIG_X86_APM_BOOT` is enabled.
- It builds `cpustr.h` first because `cpu.o` depends on it.
- It sets up real-mode build flags using `REALMODE_CFLAGS`.
- It builds the compressed subdirectory’s `vmlinux`, converts that to a raw `vmlinux.bin`, links and objcopies the setup side, then concatenates `setup.bin` with `vmlinux.bin` to form `bzImage`.
- Optional image targets invoke `genimage.sh` with boot arguments and initrd parameters.

## Dependencies
- The file depends on top-level exported variables like `REALMODE_CFLAGS`.
- `zoffset.h` depends on symbol extraction from `boot/compressed/vmlinux`.
- `CONFIG_X86_APM_BOOT` controls whether `apm.o` is part of the setup binary.
- External host tools include `mkcpustr`, `NM`, `objcopy`, `dd`, and `bash` for `genimage.sh`.

## Integration Points
- `arch/x86/Makefile` calls into this Makefile for `bzImage` and other boot targets.
- The generated `zoffset.h` is consumed by `header.o`, tying real-mode setup code to the compressed payload’s symbol layout.
- The compressed boot Makefile is a strict dependency because `vmlinux.bin` is derived from `compressed/vmlinux`.

## Risks
- Link order in `setup-y`, especially the `video-*` objects, is documented as semantically important.
- The Makefile mixes generated headers, real-mode linking, and final image packaging; a small rule change can break boot image layout without obvious compile errors.
- Legacy image generation relies on external tools and scripts that may not exist in all environments.

## Test/Build Signals
- Successful creation of `arch/x86/boot/bzImage` is the main build signal.
- `cpustr.h` and `zoffset.h` generation validate symbol-extraction steps.
- Optional `fdimage`, `hdimage`, or `isoimage` targets provide additional packaging-level validation.
