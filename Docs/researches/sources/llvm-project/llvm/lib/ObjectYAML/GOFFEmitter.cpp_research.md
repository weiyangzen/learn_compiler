# Research: sources/llvm-project/llvm/lib/ObjectYAML/GOFFEmitter.cpp

Source group: `group-006372-c4fa48a38531`
Grouped report: `Docs/researches/groups/group-006372-c4fa48a38531_research.md`

## `sources/llvm-project/llvm/lib/ObjectYAML/GOFFEmitter.cpp`
- Purpose: minimal GOFF binary emitter for `yaml2goff`; writes only header and end logical records, using `GOFFOstream` to pack logical records into fixed-size GOFF physical records with automatic prefixes and zero fill.
- Important symbols/configuration: `GOFFOstream::makeNewRecord/write_impl/fillRecord`, `GOFFState::writeHeader/writeEnd`, big-endian helpers `binaryBe`, and EBCDIC conversion of `CharacterSetName` and `LanguageProductIdentifier`; optional module properties are emitted only when `InternalCCSID`/`TargetSoftwareEnvironment` are present.
- Dependencies/integration/risk notes: depends on `GOFFYAML::Object`, GOFF constants, endianness helpers, and EBCDIC conversion; current integration scope is narrow because `writeObject()` emits no sections or symbols, so future GOFF expansion likely lands here, and correctness is sensitive to record-size accounting.
