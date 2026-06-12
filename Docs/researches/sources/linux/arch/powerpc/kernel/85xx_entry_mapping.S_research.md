# Research: sources/linux/arch/powerpc/kernel/85xx_entry_mapping.S

## Purpose
Implements the temporary TLB choreography used on Book-E 85xx-class systems to preserve execution while invalidating existing mappings and installing a controlled entry mapping during boot or kexec transitions.

## Important APIs/Data Structures
- Assembly entry points/labels: match_TLB, next_tlb_setup

## Control Flow
The code first identifies the active TLB entry by searching PID/address-space combinations, marks it IPROT, and invalidates all other entries. It then synthesizes a temporary mapping in the opposite address space, switches execution with `rfi`, clears PID/search state, invalidates the original mapping, and finally installs either the boot entry mapping or the kexec 1:1 mapping set before jumping into the new translation context. Cleanup removes the temporary mapping at the end.

## Dependencies
- Dependencies are light; the file mostly contributes local declarations or generated-header directives.

## Integration Points
Uses Book3E MMU SPRs such as MAS0-7, PID registers, `tlbsx`, `tlbwe`, `tlbivax`, and configuration macros like `ENTRY_MAPPING_BOOT_SETUP` or `ENTRY_MAPPING_KEXEC_SETUP`. The sequence depends on constants from the surrounding low-level boot environment and on later kernel head code consuming the established mapping.

## Risks
This code executes while rewriting the translations it depends on, so mistakes are catastrophic: hangs, instruction fetch faults, or jumps into unmapped memory. Config-specific branches for boot versus kexec widen the validation surface.

## Test/Build Signals
Primary signals are successful assembly and boot on 85xx systems, plus reliable kexec transitions when the kexec path is enabled. Failures usually manifest as early boot hangs rather than recoverable runtime errors.
