# Research: sources/llvm-project/llvm/lib/MC/XCOFFObjectWriter.cpp

Source group: `group-006363-f96f76374966`
Grouped report: `Docs/researches/groups/group-006363-f96f76374966_research.md`

## `sources/llvm-project/llvm/lib/MC/XCOFFObjectWriter.cpp`
This is the main XCOFF object writer. It materializes XCOFF’s section model from MC csects, assigns addresses and symbol-table indices, records relocations, emits predefined and DWARF/exception/info sections, handles overflow relocation headers for 32-bit XCOFF, and serializes the final symbol/string tables.

Important design pieces: `XCOFFSection` wraps csects/DWARF sections with symbol and relocation vectors; `CsectSectionEntry`, `DwarfSectionEntry`, `ExceptionSectionEntry`, and `CInfoSymSectionEntry` model distinct section-header behaviors; `getCsectGroup` maps storage-mapping classes (`XMC_PR`, `XMC_RW`, `XMC_TC0`, `XMC_UL`, etc.) into `.text/.data/.bss/.tdata/.tbss`; `recordRelocation` computes `FixedValue` per XCOFF relocation class (`R_POS`, `R_TOC`, `R_RBR`, `R_REF`, TLS forms), and may emit paired `R_NEG` relocations for `A - B + cst`.

Integration role is analogous to the COFF/Mach-O writers but with stronger format-specific semantic modeling of csects and auxiliary symbol entries. Risks/study notes: many mappings are asserted rather than recovered from; undefined csects are represented specially; 32-bit relocation overflow creates `.ovrflo` headers while 64-bit cannot; exception-section handling mutates symbol aux-entry counts and trap addresses; and DWARF sections use real size plus padded memory size, so logical size vs file footprint should be tracked carefully.
