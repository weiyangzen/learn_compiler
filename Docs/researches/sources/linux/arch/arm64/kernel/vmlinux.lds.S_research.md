# Research: sources/linux/arch/arm64/kernel/vmlinux.lds.S

## Purpose
- Defines the arm64 kernel image layout, including text/rodata/data/BSS placement, special early-boot sections, and KVM hyp-specific regions.

## Important APIs/Data Structures
- Establishes key symbols such as `_text`, `_stext`, `_etext`, `swapper_pg_dir`, `idmap_pg_dir`, `__init_begin`, `__bss_start`, `_edata`, and `_end`.
- Macros like `HYPERVISOR_TEXT`, `IDMAP_TEXT`, `TRAMP_TEXT`, `HIBERNATE_TEXT`, `KEXEC_TEXT`, and `UNWIND_DATA_SECTIONS` define major section groups.
- Hyp-specific sections include `__hyp_*` text/rodata/data/bss boundaries and relocation tables when `CONFIG_KVM` is enabled.

## Control Flow
- As a linker script, control flow is layout-oriented: it orders the head text, main text, rodata, special non-kernel-mapped text, page tables, init sections, percpu data, runtime data, MMU-off data, BSS, and final debug/modinfo sections.
- Ends with a large set of `ASSERT()` checks enforcing size and alignment invariants for idmap text, hyp text, hibernate exit code, trampolines, page-directory offsets, and KVM hyp BSS alignment.

## Dependencies
- Depends on many arm64 headers for memory constants, KVM hyp image layout, page-table sizing, EFI/PECOFF padding, and generic vmlinux linker helpers.

## Integration Points
- Every arm64 early-boot path depends on the symbols and placements defined here.
- KVM nVHE/VHE hyp code relies on dedicated hyp text/rodata/data/percpu/relocation regions created by this script.
- Files like `sleep.S` and other early-boot code assume `.idmap.text` and `.mmuoff.data.*` placements from this script.

## Risks
- This file encodes global architectural invariants; small layout changes can break boot, suspend, kexec, hibernation, or KVM hypervisor relocation.
- Many assertions are there because failure would be catastrophic and hard to debug post-link.
- Section matching order matters enough that the script explicitly documents linker ambiguity concerns.

## Test/Build Signals
- The numerous `ASSERT()` lines are first-class build-time validation.
- Presence of PE/COFF padding, RELR/RELA regions, and KVM hyp sections reflects cross-feature image complexity.
