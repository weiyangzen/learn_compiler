# Research: sources/linux/drivers/memstick/core/Makefile

## Purpose
This Makefile selects MemoryStick core objects and block protocol drivers based on Kconfig symbols.

## Important APIs and Data Structures
- `obj-$(CONFIG_MEMSTICK) += memstick.o` builds the MemoryStick bus/core.
- `obj-$(CONFIG_MS_BLOCK) += ms_block.o` builds the legacy MemoryStick Standard block driver.
- `obj-$(CONFIG_MSPRO_BLOCK) += mspro_block.o` builds the MemoryStick PRO block driver.

## Control Flow
kbuild evaluates the configured symbols and includes each object in the built-in or module build. The top-level MemoryStick Makefile controls whether this directory is reached.

## Dependencies
- Depends on `MEMSTICK`, `MS_BLOCK`, and `MSPRO_BLOCK` from Kconfig.
- `ms_block.o` and `mspro_block.o` depend on the core bus symbols exported by `memstick.o`.

## Integration Points
- `memstick.o` provides the bus, host registration, request helpers, and driver registration APIs used by block drivers and host drivers.
- Block driver object selection follows `core/Kconfig`.
- Top-level debug flags can propagate from `drivers/memstick/Makefile`.

## Risks
- Building block drivers without the core object would fail, but the Makefile naturally builds `memstick.o` whenever the parent subsystem is enabled.
- Object ordering is simple; any new core object would need explicit inclusion.
- Module/built-in combinations must remain compatible with exported symbols.

## Test and Build Signals
- Build with `CONFIG_MEMSTICK=y/m` should include `memstick.o`.
- Build with `CONFIG_MS_BLOCK` or `CONFIG_MSPRO_BLOCK` should include the corresponding block driver object.
- Link/modpost should confirm exported core symbols satisfy block and host driver references.
