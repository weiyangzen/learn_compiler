# Research: sources/linux/security/yama/Makefile

## Purpose
Builds the Yama LSM object when its Kconfig symbol is enabled.

## Important APIs/Data Structures
Maps `obj-$(CONFIG_SECURITY_YAMA)` to `yama.o` and composes `yama-y` from `yama_lsm.o`.

## Control Flow
Kbuild includes or omits the Yama object solely from `CONFIG_SECURITY_YAMA`.

## Dependencies
Depends on Kbuild and the local `yama_lsm.c` source file.

## Integration Points
Connects the Kconfig option to the kernel security object list.

## Risks
Small file with low logic risk; incorrect object naming would silently drop the LSM from builds.

## Test/Build Signals
Successful build produces `security/yama/yama.o` from `yama_lsm.o` when enabled.
