# Research: sources/llvm-project/llvm/lib/Target/ARM/MCTargetDesc/ARMELFStreamer.cpp

Source group: `group-006488-1644c502fdcb`
Grouped report: `Docs/researches/groups/group-006488-1644c502fdcb_research.md`

## `sources/llvm-project/llvm/lib/Target/ARM/MCTargetDesc/ARMELFStreamer.cpp`
- Purpose: ARM-specific ELF streamer/target streamer implementation for textual directives, ELF mapping symbols (`$a/$t/$d`), `.ARM.attributes`, and EHABI unwind section emission.
- Important symbols: `ARMTargetAsmStreamer` prints ARM directives in assembly form; `ARMTargetELFStreamer` records high-level attributes and forwards EH/unwind actions; `ARMELFStreamer` extends `MCELFStreamer` to inject mapping symbols, emit raw instructions/data with ARM/Thumb state, and build `.ARM.exidx`/`.ARM.extab` entries.
- Dependencies: `ARMMCTargetDesc.h`, `ARMUnwindOpAsm.h`, `ARMMCAsmInfo.h`, `Utils/ARMBaseInfo.h`, ARM build-attributes/EHABI support, `MCELFStreamer`, `MCSectionELF`, and `MCSymbolELF`.
- Integration role: this is where parser/emitter state becomes ARM ELF object-file conventions: section attributes, Thumb-function marking, TLS descriptor annotations, execute-only `.text` handling, and exception metadata all converge here.
- EHABI path: `emitFnStart/emitFnEnd`, `emitSetFP`, `emitMovSP`, `emitPad`, `emitRegSave`, and `emitUnwindRaw` accumulate unwind state and serialize compact opcodes either inline in `.ARM.exidx` for personality 0 or via `.ARM.extab`; Android suppresses the GC-protecting `R_ARM_NONE` personality relocation.
- Mapping-symbol behavior: data/code boundaries are inferred from emission APIs rather than explicit directives; `LastEMSInfo` tracks per-section state and delays `$d` creation until data is confirmed, avoiding redundant symbols.
- Risks/study notes: this file is stateful and order-sensitive; missing `FlushPendingOffset`/`FlushUnwindOpcodes` calls would corrupt unwind streams, and any new emission path must preserve `$a/$t/$d` transitions or disassemblers/debuggers may misclassify bytes.
