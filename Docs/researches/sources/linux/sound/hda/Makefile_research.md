# Research: sources/linux/sound/hda/Makefile

## Purpose
This Makefile controls build ordering for the top-level HD-Audio subtree.

## Important APIs/Data Structures
The important Kbuild lines add `core/` unconditionally, then add `common/`, `codecs/`, and `controllers/` when `CONFIG_SND_HDA` is enabled.

## Control Flow
Kbuild always descends into `core/`. When HD-Audio is enabled, it builds common code, codecs, and finally controllers. A comment documents that controllers must be last so codec drivers are hooked before PCI probe when built into the kernel.

## Dependencies
It depends on `CONFIG_SND_HDA` and Kbuild subdirectory traversal. It assumes controller probe ordering can be influenced by object/subdir order.

## Integration Points
This file ties the HDA Kconfig symbols to build directories. It directly affects codec/controller initialization ordering and therefore runtime binding.

## Risks
Changing the order can break built-in kernel probing by letting controllers initialize before codec drivers. Making `core/` unconditional means its own Makefile/Kconfig must avoid building inappropriate objects.

## Test/Build Signals
Validation is successful builds with `CONFIG_SND_HDA` disabled, module-enabled, and built-in. Runtime signal for built-in configurations is codec drivers being registered before HDA PCI controller probe.
