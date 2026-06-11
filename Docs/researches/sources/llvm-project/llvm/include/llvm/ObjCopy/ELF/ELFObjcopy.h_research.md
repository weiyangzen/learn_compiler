# Research: sources/llvm-project/llvm/include/llvm/ObjCopy/ELF/ELFObjcopy.h

Source group: `group-006223-605db496d27b`
Grouped report: `Docs/researches/groups/group-006223-605db496d27b_research.md`

## `sources/llvm-project/llvm/include/llvm/ObjCopy/ELF/ELFObjcopy.h`
Purpose: declares ELF backend entry points for normal ELF objects plus IHex/raw-binary input modes. Important symbols: `executeObjcopyOnIHex`, `executeObjcopyOnRawBinary`, and `executeObjcopyOnBinary`. Dependencies: `Compiler.h`, forward declarations for `MemoryBuffer`, `ELFObjectFileBase`, `raw_ostream`. Integration role: covers both ELF object rewriting and conversion/wrapping workflows from non-ELF inputs. Risks/study notes: the existence of separate IHex/raw-binary paths means caller format detection must be correct before dispatch.
