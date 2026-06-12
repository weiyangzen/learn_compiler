# Research: sources/llvm-project/lld/ELF/ARMErrataFix.cpp

## Purpose
This file implements lld's workaround for Arm Cortex-A8 erratum 657417. The erratum can occur when a 32-bit Thumb-2 branch instruction spans two 4 KiB regions and branches into the first region. The linker mitigation redirects the problematic branch to a synthetic patch section containing a safe branch to the original target.

The pass is address-dependent and may need multiple iterations because inserted patch sections can move later code onto or away from the problematic boundary.

## Important APIs and Data Structures
- `ARMErr657417Patcher::createFixes()` is the pass entry point. It scans executable output sections and inserts patch sections when required.
- `Patch657417Section` is a 4-byte executable synthetic section named `.text.patch`. It records the patched `InputSection`, branch offset, decoded branch instruction, patch symbol, and whether the patch should be written in ARM state.
- `ScanResult` carries the branch offset, decoded branch instruction, and optional relocation at that branch.
- Instruction helpers include `is32bitInstruction`, `isBcc`, `isB`, `isBLX`, `isBL`, and `is32bitBranch`.
- `getThumbDestAddr()` decodes a branch destination when no relocation exists.
- `branchDestInFirstRegion()` and `patchInRange()` implement the address checks specific to the erratum and patch reachability.
- `sectionMap` is populated by mapping symbols and restricts scanning to Thumb code ranges.

## Control Flow
`createFixes()` lazily initializes mapping-symbol ranges, then scans allocated executable output sections. For each `InputSectionDescription`, `patchInputSectionDescription()` skips synthetic sections, walks Thumb ranges from `$t` up to the next non-Thumb marker or section end, and repeatedly calls `scanCortexA8Errata657417()`.

`scanCortexA8Errata657417()` aligns the scan offset to the candidate page position where the preceding instruction starts at `0xffa` and the branch starts at `0xffe`. It reads two Thumb-2 32-bit instructions, verifies that the first is non-branch and the second is one of the affected branch encodings, locates a matching branch relocation if present, checks that the destination is in the first 4 KiB region, and checks that a patch section placed after the input section remains reachable.

`implementPatch()` then handles relocation and no-relocation cases. With an existing relocation, it creates a patch relocation to the original destination, adjusts for ARM-state patches when a branch/link target is ARM, and redirects the original relocation to the patch symbol. Without an existing relocation, it creates a patch that can compute the original branch destination from the saved instruction and adds a relocation from the original branch to the patch.

`insertPatches()` uses a thunk-like placement strategy with Thumb conditional branch range as the limiting case, assigns provisional `outSecOff` values, and merges patches into `isd.sections`. Later address assignment recomputes exact offsets.

## Dependencies
This file depends on lld ELF section, symbol, relocation, synthetic section, target, output-section, and linker-script abstractions. It uses LLVM endian helpers for Thumb halfword encoding, `alignTo`, `alignDown`, `stable_sort`, `unique`, and `find_if`.

It depends on ARM target relocation support for `R_ARM_THM_JUMP19`, `R_ARM_THM_JUMP24`, `R_ARM_THM_CALL`, and `R_ARM_JUMP24`, including implicit-addend decoding for branch instructions.

## Integration Points
- Declared by `ARMErrataFix.h` and invoked by the ARM ELF link flow when the Cortex-A8 657417 fix is enabled.
- Emits patch symbols named `__CortexA8657417_<addr>` and mapping symbols `$a` or `$t` for patch sections.
- Mutates existing branch relocations or adds new ones to input sections, then inserts `Patch657417Section` instances into `InputSectionDescription`.
- Relies on ARM ABI mapping symbols `$a`, `$t`, and `$d` to avoid scanning ARM code or data while looking for Thumb-only erratum sequences.

## Risks
- Correctness depends on exact page-offset arithmetic and Thumb instruction decoding; off-by-two or endian mistakes would either miss real errata or patch safe code.
- Existing relocation handling must preserve PLT/thunk redirection. The relocated patch branch must still participate in later target processing.
- Patches are only emitted if the original branch can reach a patch after the input section. Extremely large sections can trigger skipped fixes and warnings.
- The implementation assumes useful mapping symbols. Missing `$t` symbols can cause vulnerable Thumb code to be skipped.
- The log message says `cortex-a8-657419` while the erratum is 657417, which is a diagnostic typo risk.

## Test/Build Signals
- Tests should place affected Thumb-2 branch sequences at addresses ending in `0xffe`, with and without relocations, and verify safe patch sections and branch rewrites.
- Coverage should include Bcc.w, B.w, BL.w, BLX.w, ARM-destination patch selection, no-relocation intra-section branches, unreachable patch warnings, and repeated passes after address shifts.
- Build signals are successful compilation with ARM target relocation helpers and link tests that inspect disassembly, relocations, mapping symbols, and warning output.
