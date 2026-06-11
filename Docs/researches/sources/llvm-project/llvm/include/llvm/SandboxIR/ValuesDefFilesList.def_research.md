# Research: sources/llvm-project/llvm/include/llvm/SandboxIR/ValuesDefFilesList.def

Source group: `group-006230-19dfafd197bb`
Grouped report: `Docs/researches/groups/group-006230-19dfafd197bb_research.md`

## `sources/llvm-project/llvm/include/llvm/SandboxIR/ValuesDefFilesList.def`
Purpose: include list for all SandboxIR value-definition registries across specializations.

Important symbols/configuration: includes core `llvm/SandboxIR/Values.def` and vectorizer-specific `llvm/Transforms/Vectorize/SandboxVectorizer/SandboxVectorizerIRValues.def`.

Dependencies: acts purely as a registry combiner.

Integration role: lets common code generate enums/friend lists/opcode names that include both base SandboxIR and specialization extensions.

Risks: ordering matters because enum/value-generation macros consume the combined stream. Any specialization file can extend the core taxonomy globally.

Study notes: this is the extension seam for alternative SandboxIR IR specializations.
