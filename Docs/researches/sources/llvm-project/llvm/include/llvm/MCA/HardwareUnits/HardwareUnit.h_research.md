# Research: sources/llvm-project/llvm/include/llvm/MCA/HardwareUnits/HardwareUnit.h

Source group: `group-006223-605db496d27b`
Grouped report: `Docs/researches/groups/group-006223-605db496d27b_research.md`

## `sources/llvm-project/llvm/include/llvm/MCA/HardwareUnits/HardwareUnit.h`
Purpose: minimal polymorphic base for simulated hardware blocks. Important symbols: `HardwareUnit` deletes copy/assignment and exposes only default ctor plus virtual dtor. Dependencies: only `Compiler.h` for `LLVM_ABI`. Integration role: common base for LSU, register file, scheduler, RCU, etc., mainly to guarantee correct destruction through base pointers. Risks/study notes: this header carries no behavior; real semantics live in derived units.
