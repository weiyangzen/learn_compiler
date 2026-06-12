# Research: sources/linux/arch/arm/boot/dts/intel/socfpga/Makefile

## Purpose
Enumerates the sizable DTB matrix for Intel SoCFPGA platforms across Cyclone V and Arria families, including multiple storage-configuration variants for some boards.

## Important APIs/Data Structures
The file uses `dtb-$(CONFIG_ARCH_INTEL_SOCFPGA)` to list many `socfpga_*` and `socfpga-*` targets, often repeating one hardware platform under `emmc`, `qspi`, and `sdmmc` variants.

## Control Flow
The entire list is gated by one SoCFPGA architecture symbol. Board-specific storage permutations are encoded as separate DTB targets rather than generated mechanically.

## Dependencies
Depends on the numerous SoCFPGA DTS source files and on common ARM DTB compilation rules.

## Integration Points
This leaf makefile is the SoCFPGA build catalog beneath `dts/intel`, mapping a large FPGA/SoC platform ecosystem into explicit DTB outputs that packaging and board bring-up workflows can consume.

## Risks
Explicit enumeration of many storage variants is easy to let drift from source reality. Because there is no abstraction for common board families, additions or removals require careful manual editing to preserve coverage symmetry.

## Test/Build Signals
With `CONFIG_ARCH_INTEL_SOCFPGA=y`, the build should emit the listed Arria and Cyclone SoCFPGA DTBs, including media-specific variants. Missing outputs often indicate stale manifest entries or missing DTS files rather than make logic errors.
