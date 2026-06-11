# Research: sources/llvm-project/llvm/lib/CodeGen/AsmPrinter/EHStreamer.cpp

Source group: `group-006273-988da98cce3d`
Grouped report: `Docs/researches/groups/group-006273-988da98cce3d_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/AsmPrinter/EHStreamer.cpp`
- Purpose: generic exception-table emitter for DWARF-style LSDA consumers, covering action tables, call-site tables, and type/filter tables across Itanium, SjLj, Wasm, and AIX-adjacent paths.
- Important symbols: `sharedTypeIDs` enables action-table dedup; `computeActionsTable` builds chained `ActionEntry`s and `FirstActions`; `computePadMap` maps EH labels to landing-pad ranges; `computeCallSiteTable` derives `CallSiteEntry`/`CallSiteRange` sequences from machine code and landing-pad metadata; `emitExceptionTable` serializes LSDA headers, call-site tables, actions, and type infos.
- Dependencies/configuration: depends on `MachineFunction` landing-pad metadata, `MCAsmInfo` EH mode, `TargetLoweringObjectFile` encodings, LEB128 support, PIC mode, basic-block sections, and `AsmPrinter` emission helpers.
- Integration role: common backend utility used by target-specific EH handlers (`WasmException`, `WinException` inheritance for some paths) to emit language/ABI-neutral LSDA structure while letting subclasses override pieces like call-site computation or type-info emission.
- Risks/study notes: there are multiple ABI-specific header layouts and offset calculations, including a fallback path when assemblers cannot encode `uleb128(label2-label1)`; off-by-one/size bugs here would corrupt unwind metadata rather than fail loudly. Basic-block-sections support is partial and explicitly blocked on some assembler capability combinations.
