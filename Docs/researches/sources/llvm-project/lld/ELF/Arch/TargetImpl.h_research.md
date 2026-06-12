# Research: sources/llvm-project/lld/ELF/Arch/TargetImpl.h

## Purpose

This header provides a target-independent helper for architecture implementations that perform branch-to-branch optimization. It encapsulates the common traversal and safety checks while letting each target provide relocation-specific callbacks for identifying, following, and redirecting control-transfer relocations.

## Important APIs/data structures

The key API is the function template `applyBranchToBranchOptImpl`. It takes three callback objects:

- `getControlTransferAddend`, which recognizes an eligible relocation and returns its effective branch addend.
- `getBranchInfoAtTarget`, which checks whether a target address lands on a branch instruction and returns that branch relocation plus effective addend.
- `redirectControlTransferRelocations`, which mutates the original relocation to branch directly to the final target.

The helper operates over `Ctx`, `ELFFileBase`, `InputSectionBase`, `InputSection`, `Relocation`, `Defined`, and `SectionBase` objects.

## Control flow

The helper walks all object files in `ctx.objectFiles`, then each regular `InputSection` inside each file. For each relocation, it asks the target callback whether the relocation is an eligible control transfer. If so, it resolves the referenced symbol to a safe executable regular target section.

The nested `getRelocBranchInfo` lambda filters out preemptible symbols, GNU ifuncs, absolute or sectionless symbols, non-executable targets, writable executable targets, and non-regular sections. For accepted targets, it calls the target’s `getBranchInfoAtTarget`.

If the first target is itself a branch, the helper follows up to five chained branch targets to avoid loops. It then invokes the target’s redirect callback to mutate the original relocation.

## Dependencies

The header includes `InputFiles.h`, `InputSection.h`, `Relocations.h`, `Symbols.h`, and LLVM ELF constants. It depends on the architecture backend to understand instruction encodings and relocation semantics, while this header owns the common object/section traversal and safety filter.

## Integration points

The visible integration point in this work item is `X86_64.cpp`, where `X86_64::applyBranchToBranchOpt` calls this template with x86-64-specific callbacks. Other target backends can reuse it if they can safely identify branch instructions and rewrite relocations without editing instruction bytes.

## Risks

The helper mutates relocation arrays while reading relocations from other sections, so its comment requires serial execution. The safety filter is deliberately conservative, but target callbacks still carry correctness risk: a false positive can redirect a non-control reference, while following too many or too few branch chains can miss opportunities or create surprising behavior. The fixed five-iteration cap prevents infinite loops but may stop before a rare long jump chain.

## Test/build signals

This header is included by architecture sources, so build coverage comes through `lldELF`. Runtime validation should come from target-specific branch-to-branch optimization tests that compare final branch targets, symbol-preemption behavior, ifunc exclusion, writable/non-executable section exclusion, and loop handling.
