# Research: sources/linux/arch/x86/coco/Makefile

## Purpose
Defines the top-level x86 confidential-computing object layout and a few special compile flags for the common CoCo core.

## Important APIs/Data Structures
- Removes `-pg`, disables KASAN for `core.o`, and adds `-fno-stack-protector` to keep the common CoCo core suitable for low-level use.
- `obj-y += core.o` always builds the generic CoCo capability logic.
- Conditional subdirectories `tdx/` and `sev/` are added based on `CONFIG_INTEL_TDX_GUEST` and `CONFIG_AMD_MEM_ENCRYPT`.

## Control Flow
The build always compiles `core.o` with reduced instrumentation, then conditionally descends into vendor-specific subtrees according to kernel configuration. There is no runtime behavior here; it shapes which CoCo pieces exist at all.

## Dependencies
Depends on the kernel build system and the vendor-specific subdirectories being present when their configs are enabled.

## Integration Points
This makefile is the build root that ties the generic CoCo capability layer to Intel TDX and AMD SEV implementations.

## Risks
Instrumentation flags matter because this code feeds low-level memory-encryption decisions; relaxing them could introduce unsupported runtime hooks. Missing config gating would either omit needed guest support or drag in unused vendor code.

## Test/Build Signals
Build signal is the expected set of CoCo objects appearing in the x86 build for a given configuration. Runtime signal is indirect through the presence or absence of vendor CoCo support.
