# Research: sources/linux/arch/alpha/boot/Makefile

## Purpose
Alpha boot-image Makefile that strips `vmlinux`, builds boot headers/loaders, compresses images, and assembles SRM and BOOTP boot artifacts.

## Important APIs/Data Structures
- targets/rules: $(obj)/bootimage, $(obj)/bootpfile, $(obj)/bootpzfile, $(obj)/vmlinux.gz, $(obj)/main.o, $(obj)/bootp.o, $(obj)/bootpz.o, $(obj)/ksize.h, $(obj)/kzsize.h, $(obj)/vmlinux, $(obj)/vmlinux.nh, $(obj)/vmlinux.nh.gz, $(obj)/tools/lxboot, $(obj)/tools/bootlx, $(obj)/tools/bootph, $(obj)/tools/bootpzh
- key variables: hostprogs, targets, OBJSTRIP, KBUILD_HOSTCFLAGS, BOOTCFLAGS, quiet_cmd_strip, quiet_cmd_objstrip, OSFLAGS_vmlinux.nh, OSFLAGS_lxboot, OSFLAGS_bootlx, OSFLAGS_bootph, OSFLAGS_bootpzh, LDFLAGS_bootloader, LDFLAGS_bootpheader, LDFLAGS_bootpzheader, OBJ_bootlx

## Control Flow
GNU make evaluates variable assignments first, then activates the relevant targets depending on the requested goal. The interesting flow here is the dependency graph between generated artifacts, phony preparation targets, and recursive descents into subdirectories.

## Dependencies
- system/library features touched directly: strip, gzip

## Integration Points
- Consumes the architecture `vmlinux`, host tools, and optional `INITRD` to produce deployable Alpha boot images.
- The rules participate in a larger recursive make graph; the target names listed here are entry points or intermediates, not self-contained standalone scripts.

## Risks
- Heavily architecture-specific behavior means small ABI, calling-convention, or unwind-metadata changes can invalidate assumptions without obvious compile failures.
- These files change policy or build graph behavior globally, so a local-looking edit can ripple into many unrelated targets.

## Test/Build Signals
- The practical signal is whether the declared targets generate expected artifacts and whether recursive make goals succeed without stale or missing intermediates.
