# Research: sources/llvm-project/bolt/lib/Rewrite/LinuxKernelRewriter.cpp

## Purpose

`LinuxKernelRewriter.cpp` preserves Linux kernel metadata that references instructions or functions while BOLT rewrites x86-64 kernel code. It parses kernel-specific tables, annotates instructions and functions, disables rewriting where support is incomplete, emits relocations for metadata that can be updated, rewrites ORC unwind and static key data, and validates post-emit ordering constraints.

## Important APIs and Data Structures

- `LKVersion` stores parsed kernel major, minor, and revision numbers from `linux_banner`.
- `ORCState` models ORC unwind entries with stack pointer, base pointer, and info fields.
- `AddressExtractor : DataExtractor` adds 32-bit and 64-bit PC-relative address readers.
- `LinuxKernelRewriter final : MetadataRewriter` implements pre-CFG, post-CFG, pre-emit, and post-emit hooks.
- `InstructionFixup` records section offsets that need relocations against instruction labels.
- ORC state includes `.orc_unwind`, `.orc_unwind_ip`, `ORCListEntry`, `ORCEntries`, and `NumORCEntries`.
- Static key state includes `StaticKeysJumpSection`, `JumpInfoEntry`, `JumpInfo`, and `NopIDs`.
- Static call, exception, paravirtual, bug, alternative-instruction, and PCI fixup tables each have section handles and per-table parsing or rewrite methods.

## Control Flow

The pre-CFG initializer detects the Linux version, processes kernel symbol tables, reads or annotates `.smp_locks`, static calls, exception tables, paravirtual patch sites, bug tables, alternative instructions, ORC tables, PCI fixups, and static key jump tables. Most readers validate section sizes, decode PC-relative entries, find containing `BinaryFunction` objects, attach `MCInst` annotations, and record labels or table IDs for later updates.

The post-CFG initializer propagates ORC state through basic blocks and marks functions with alternative instructions non-simple. The pre-emit finalizer disables unsupported exception and paravirtual rewrites, emits ORC tables, adds relocations for static calls, static keys, bug entries, and SMP lock fixups, and converts static key dynamic branches to unconditional jumps for relaxation. The post-emit finalizer converts selected static key jumps to NOPs in emitted function images and validates that rewritten ORC IP entries remain sorted.

## Dependencies

The rewriter depends on BOLT `BinaryContext`, `BinaryFunction`, `BinaryBasicBlock`, `MCPlusBuilder` instruction annotations, relocation creation, section content access, disassembly support, and command-line options. It also depends on LLVM data extraction, binary stream writing, dense sets, regex parsing, and x86-64 ELF relocation constants.

## Integration Points

`createLinuxKernelRewriter()` registers this metadata rewriter under `linux-kernel-rewriter`. The pass interacts with the main rewrite pipeline through `BinaryFunction::setSimple(false)`, `setIgnored()`, instruction annotations, branch registration, section relocations, and post-emit image patching. Its output is consumed by section finalization, relocation processing, function emission, and kernel runtime mechanisms such as ORC unwinding, static calls, jump labels, exception handling, and bug lookup.

## Risks

Every table has strict format and addressing assumptions. Bad sizes, missing start/stop symbols, duplicate annotations, unresolved instructions, invalid branch sizes, or unsorted ORC output can abort the rewrite. Several features intentionally disable rewriting instead of fully updating metadata, including exception-table functions, paravirtual patch sites, and alternative instructions. Static keys are especially sensitive because the code changes branch instructions before final relaxation and later patches some to NOPs. ORC rewriting assumes enough reserved table space and sorted cold-fragment placement. The implementation is x86-64 oriented through relocation types and kernel table formats.

## Test and Build Signals

Tests should cover kernels or fixtures with each supported metadata section: `__ksymtab`, `.smp_locks`, `.orc_unwind*`, static call sites, `__ex_table`, `.parainstructions`, `__bug_table`, `.altinstructions`, `.pci_fixup`, and `__jump_table`. Runtime signals include `BOLT-INFO: Linux kernel version is ...`, parsed-entry counts for each table, dump-option output, warnings for unsupported or unmatched addresses, static key short/long jump counts, and ORC validation after emission. Build signals include successful use of instruction annotations, relocations, and `BinaryStreamWriter`.
