# Research: sources/llvm-project/llvm/include/llvm/MC/MCGOFFAttributes.h

Source group: `group-006220-9133c107aaad`
Grouped report: `Docs/researches/groups/group-006220-9133c107aaad_research.md`

## `sources/llvm-project/llvm/include/llvm/MC/MCGOFFAttributes.h`
Purpose: declarative attribute bundles for GOFF symbol/section record kinds. Important symbols: `GOFF::SDAttr`, `EDAttr`, `LDAttr`, `PRAttr`, `ERAttr`, and predefined class names like `CLASS_CODE64`, `CLASS_DATA64`, `CLASS_PPA2`. Dependencies: GOFF binary enums and `StringRef`. Integration role: gives `MCContext`/GOFF streamer/writer typed configuration for the multidimensional GOFF section/symbol model. Risks/study notes: GOFF concepts differ substantially from ELF/COFF; comments explain SD/ED/LD/PR relationships and are necessary context for understanding why MCSectionGOFF nesting exists.
