# Research: sources/linux/arch/riscv/errata/sifive/errata.c

## Purpose
This file implements SiFive errata detection and text patch application for the RISC-V alternative framework.

## Important APIs/data structures
`struct errata_info_t` pairs a short name with a probe callback. The current table covers `cip-453` and `cip-1200`. The main control functions are `sifive_errata_probe()` and `sifive_errata_patch_func()`.

## Control flow
Probe callbacks examine `archid` and `impid` ranges to determine applicability. `errata_cip_1200_check_func()` also forces `tlb_flush_all_threshold = 0` under MMU builds when the erratum applies. `sifive_errata_patch_func()` skips early boot, computes the required errata bitmask, walks the vendor-tagged alternative entries, validates patch IDs, and patches matching instruction sequences under `text_mutex`.

## Dependencies
It depends on the RISC-V alternative-patching infrastructure, vendor IDs, errata ID enums, and MMU TLB-flush state for CIP-1200 handling.

## Integration points
The architecture errata dispatcher invokes this callback for SiFive-tagged alternative entries. The separate `errata_cip_453.S` file provides trap-handler code associated with one of the supported errata.

## Risks
The probe logic is ID-range based, so any misunderstanding of affected silicon revisions can over- or under-apply patches. CIP-1200 also changes global TLB-flush behavior, making the workaround broader than simple instruction replacement.

## Test/build signals
Signals include correct runtime detection on affected SiFive cores, successful patch application, and regression testing around page faults and TLB flushing.
