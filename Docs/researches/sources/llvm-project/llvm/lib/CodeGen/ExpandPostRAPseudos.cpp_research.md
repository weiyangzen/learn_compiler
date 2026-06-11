# Research: sources/llvm-project/llvm/lib/CodeGen/ExpandPostRAPseudos.cpp

Source group: `group-006277-51a990bc2a7b`
Grouped report: `Docs/researches/groups/group-006277-51a990bc2a7b_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/ExpandPostRAPseudos.cpp`
- Purpose: expands post-register-allocation pseudo instructions, mainly `COPY` and `SUBREG_TO_REG`, into concrete machine operations.
- Important symbols/config: `ExpandPostRA::run()` walks pseudos; `LowerSubregToReg()` lowers `SUBREG_TO_REG`, possibly replacing dead/identity cases with `KILL`; target hook `expandPostRAPseudo` gets first chance.
- Dependencies: `TargetInstrInfo::lowerCopy`, `copyPhysReg`, `TargetRegisterInfo::getSubReg`, machine CFG/loop/dom analyses only for preservation declarations.
- Integration role: late machine pass after register allocation, preserving CFG, loops, and dominators.
- Risks: assumes physical-register operands for `SUBREG_TO_REG`; unreachable on `INSERT_SUBREG`/`EXTRACT_SUBREG` means earlier passes must have removed them.
- Study notes: the subtle part is adding an implicit def of the full destination register after the physical subregister copy so later uses see the enclosing register live.
