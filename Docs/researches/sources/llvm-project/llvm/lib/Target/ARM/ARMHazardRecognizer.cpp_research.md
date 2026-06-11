# Research: sources/llvm-project/llvm/lib/Target/ARM/ARMHazardRecognizer.cpp

Source group: `group-006476-809e6f2f746f`
Grouped report: `Docs/researches/groups/group-006476-809e6f2f746f_research.md`

## `sources/llvm-project/llvm/lib/Target/ARM/ARMHazardRecognizer.cpp`
Purpose: implements two post-RA scheduling hazard recognizers for ARM: one for floating-point multiply-accumulate latency hazards, and one for data-bank conflicts between nearby loads.

Important symbols/configuration:
- Hidden command-line knobs:
  - `arm-data-bank-mask`: overrides CPU-provided data-bank mask used in bank-conflict detection.
  - `arm-assume-itcm-bankconflict`: forces constant-pool accesses to be treated as bank-conflicting, assuming ITCM placement.
- `hasRAWHazard(...)`: limited RAW dependency detector for VFP/NEON consumers following FP MLx instructions.
- `ARMHazardRecognizerFPMLx::getHazardType`: flags a 4-cycle hazard after `VMLA/VMLS`-like defs when the next FP/NEON instruction can stall, optionally skipping over one general-domain instruction.
- `getBaseOffset(...)`: decodes selected ARM/Thumb load addressing modes into base operand plus constant offset for bank-conflict analysis.
- `ARMBankConflictHazardRecognizer::getHazardType`: compares the candidate load against recently emitted loads using one-cycle lookback. It handles:
  - same-base IR values via `GetPointerBaseWithConstantOffset`
  - fixed-stack pseudo values via `MachineFrameInfo`
  - constant-pool pseudo values
  - SP-relative accesses decoded from instruction operands
- `CheckOffsets`: bank conflict iff `(O0 ^ O1) & DataMask == 0`.

Dependencies:
- ARM scheduling metadata (`ARMII::DomainMask`, addressing mode flags, subtarget muxed-unit queries).
- LLVM machine scheduling (`ScheduleDAG`, `SUnit`, `ScheduleHazardRecognizer`).
- Alias-ish address reasoning from IR values (`GetPointerBaseWithConstantOffset`) and frame-info pseudo source values.

Integration role:
- Feeds hazard decisions to the post-RA scheduler to avoid hardware stalls that are not captured purely by generic itinerary/dependency modeling.
- Connects target-specific memory-bank topology and VFP/NEON pipeline quirks into scheduling.

Risks:
- RAW detection for FP MLx is explicitly incomplete for integer instructions and intentionally narrow.
- Bank-conflict logic only handles a subset of addressing modes and ignores large/complex memory ops; false negatives are possible outside covered patterns.
- Conflict tracking is only one-cycle lookback (`MaxLookAhead = 1`), so it models a very specific hazard window.
- Correctness depends on `MachineMemOperand` quality and on stack/object identity recovery from IR or pseudo values; missing metadata weakens detection.

Study notes:
- The FP recognizer is latency-oriented and stateful (`LastMI`, `FpMLxStalls`), while the bank recognizer is memory-pattern-oriented and compares current load against `Accesses`.
- `getBaseOffset` is the key decoder for stack/SP-relative conflict detection; extending hazard coverage likely starts there.
- The bank-conflict recognizer only considers non-store loads with one memoperand and size `<= 4`, which sharply narrows scope.
