# Research: sources/linux/arch/powerpc/lib/copypage_power7.S

## Purpose
This file contains the Power7-specific whole-page copy routine used as an optimized alternative to the generic `copy_page` implementation.

## Important APIs/Data Structures
The single API is `_GLOBAL(copypage_power7)`. Important internal pieces are the `DCBT_SETUP_STREAMS` prefetch setup, the optional Altivec/VMX path guarded by `CONFIG_ALTIVEC`, and the calls to `enter_vmx_ops` / `exit_vmx_ops`.

## Control Flow
The routine configures hardware stream prefetch for both source and destination using page-aligned addresses and page-size-dependent stream depth. If Altivec is available and `enter_vmx_ops` succeeds, it copies the page in 128-byte VMX chunks using `lvx`/`stvx` on eight vector registers per iteration, then tail-calls `exit_vmx_ops`. Otherwise it falls back to a non-VMX path that saves a large GPR set and copies 128 bytes per iteration with scalar doubleword loads/stores.

## Dependencies
It relies on PowerPC page constants, low-level prefetch macros from `asm/ppc_asm.h`, and the surrounding VMX state-management helpers defined elsewhere in the architecture code.

## Integration Points
The generic `copy_page` implementation can be feature-patched to branch here. That makes this file part of the runtime-selected MM page-copy path on capable CPUs.

## Risks
The implementation is performance-driven and tightly coupled to VMX state discipline. Mismanaging the save/restore or stream setup would affect page copying globally. It also assumes page alignment and the expected POWER7 cache behavior.

## Test/Build Signals
The makefile adds this object for `CONFIG_PPC_BOOK3S_64`. There is no standalone selftest; the main signal is its use as the alternate branch target from `copypage_64.S`.
