# Research: sources/linux/drivers/media/platform/cadence/Makefile

## Purpose
This Makefile maps Cadence CSI-2 Kconfig symbols to their receiver and transmitter driver objects.

## Important APIs/data structures
The build rules are `obj-$(CONFIG_VIDEO_CADENCE_CSI2RX) += cdns-csi2rx.o` and `obj-$(CONFIG_VIDEO_CADENCE_CSI2TX) += cdns-csi2tx.o`. There are no runtime data structures in this file.

## Control flow
kbuild evaluates each `CONFIG_` symbol independently, allowing RX, TX, both, or neither to be built.

## Dependencies
The file depends on the Cadence Kconfig symbols. Source dependencies are contained in the respective C files.

## Integration points
It is the build integration point for Cadence media platform drivers under the parent media platform build tree.

## Risks
Future multi-file driver splits would require changing these single-object rules. Otherwise risk is limited to symbol/name mismatches.

## Test/build signals
Enabling `CONFIG_VIDEO_CADENCE_CSI2RX` should compile `cdns-csi2rx.o`; enabling `CONFIG_VIDEO_CADENCE_CSI2TX` should compile `cdns-csi2tx.o`.
