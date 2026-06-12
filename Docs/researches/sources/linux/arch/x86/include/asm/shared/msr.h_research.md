# Research: sources/linux/arch/x86/include/asm/shared/msr.h

## Purpose
Provides a thin wrapper/ABI header for shared x86 low-level ABI definitions. It centralizes declarations used by nearby x86 code so implementation files can share a stable contract without duplicating low-level constants or prototypes.

## Important APIs/Data Structures
- Key structures: `msr`
- Functions/helpers surfaced here: `raw_rdmsr`, `raw_wrmsr`
- Notable macros/constants: `_ASM_X86_SHARED_MSR_H`

## Control Flow
Inline helpers like `raw_rdmsr`, `raw_wrmsr` encode the fast path directly in callers, so control flow is partly compiled into each include site rather than funneled through one C file. Macro definitions such as `_ASM_X86_SHARED_MSR_H` steer compile-time selection, register layout, or instruction encoding before any runtime logic executes.

## Dependencies
- Includes: none directly; this header stands mostly on built-in preprocessor/types context.
- Data/type definitions referenced directly: `msr`

## Integration Points
- Its type layouts are consumed across subsystem boundaries; notable structures include `msr`.

## Risks
- Structure layout changes can silently break assembly, context-save code, firmware handoff, or user/kernel ABI expectations.
- Inline helper changes alter code generation in every translation unit that includes the header, which can complicate review and bisecting.
- The file participates in an ABI/shared contract, so compatibility matters more than local cleanliness.

## Test/Build Signals
- Basic signal: the header must preprocess and compile cleanly anywhere msr.h is included.
