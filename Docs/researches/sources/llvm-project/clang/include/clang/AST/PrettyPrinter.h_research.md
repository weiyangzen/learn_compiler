# Research: sources/llvm-project/clang/include/clang/AST/PrettyPrinter.h

Source group: `group-004773-942805d85e8c`
Grouped report: `Docs/researches/groups/group-004773-942805d85e8c_research.md`

## `sources/llvm-project/clang/include/clang/AST/PrettyPrinter.h`
Defines the customization surface for AST pretty-printing: `PrinterHelper`, `PrintingCallbacks`, and the large value-type `PrintingPolicy`. `PrintingPolicy` is densely packed with bitfields controlling language spelling, scope suppression, template argument elision, canonicalization, HLSL printing, lambda body suppression, and more, seeded from `LangOptions`. Integration role is broad: any decl/type/stmt pretty-printer can consume this policy and optional callbacks. Main risk is policy interaction complexity; many flags override or subtly combine with others.
