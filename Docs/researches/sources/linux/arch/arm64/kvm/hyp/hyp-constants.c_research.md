# Research: sources/linux/arch/arm64/kvm/hyp/hyp-constants.c

## Purpose
This file is a tiny kbuild helper program that emits structure size constants needed by assembly or linker-time consumers of pKVM hypervisor data structures.

## Important APIs/Data Structures
- The only entry point is `main()`.
- It emits `STRUCT_HYP_PAGE_SIZE`, `PKVM_HYP_VM_SIZE`, and `PKVM_HYP_VCPU_SIZE` via `DEFINE(...)`.

## Control Flow
- The program includes the relevant headers, evaluates `sizeof(...)` for the target structures, emits the defines, and exits.

## Dependencies
- Includes `linux/kbuild.h` for `DEFINE`.
- Pulls structure definitions from `nvhe/memory.h` and `nvhe/pkvm.h`.

## Integration Points
- Generated constants are typically consumed by assembly or build scripts that need stable offsets/sizes without including C type information directly.

## Risks
- Any structure layout change requires rebuilding generated constants; stale generated output would break assembly assumptions.

## Test/Build Signals
- Build signal is successful host-tool compilation and generated constant output.
- There are no runtime tests because this program is build-only.
