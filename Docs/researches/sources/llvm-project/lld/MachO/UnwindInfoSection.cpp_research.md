# Research: sources/llvm-project/lld/MachO/UnwindInfoSection.cpp

## Purpose
Implements generation of final `__TEXT,__unwind_info` from function symbols, `__LD,__compact_unwind`, and `__TEXT,__eh_frame` inputs. It converts pre-link compact unwind records into dyld/libunwind's indexed second-level page format.

## Important APIs/Data Structures
Key types include `CompactUnwindLayout`, `CompactUnwindEntry`, `EncodingMap`, `SecondLevelPage`, and private `UnwindInfoSectionImpl`. Important methods are `prepare`, `prepareRelocations`, `relocateCompactUnwind`, `canonicalizePersonality`, `encodePersonalities`, `finalize`, and `writeTo`.

## Control Flow
`addSymbol` records unique code addresses. `prepare` canonicalizes personality references and adds GOT entries for compact-unwind personality functions. `finalize` relocates unwind entries, sorts by function address, folds adjacent compatible entries, encodes personality indices, chooses common encodings, partitions entries into regular or compressed second-level pages, and computes final size. `writeTo` serializes the header, common encodings, personalities, first-level index, LSDA index, and page records.

## Dependencies
Depends on Mach-O input sections, layout helpers, output sections/segments, symbol table, target info, synthetic sections, LLD error/memory utilities, LLVM parallel algorithms, and compact unwind ABI definitions.

## Integration Points
Called by `Writer::scanSymbols`, `Writer::scanRelocations`, and output-section finalization. It adds GOT entries through `in.got`, reads FDEs from `ObjFile`, and anchors personality offsets relative to `in.header`.

## Risks
The format has tight ABI limits: at most three encoded personalities, 24-bit compressed function offsets, 4 KiB second-level pages, and special x86 stack-indirect folding rules. Mishandling canonicalization can create duplicate personality entries or missing GOT entries.

## Test/Build Signals
Build signals include Mach-O backend compilation. Lit tests that run `llvm-objdump`, unwind validators, exception-handling links, dead stripping, and compact-unwind/eh-frame combinations are the main behavioral coverage.
