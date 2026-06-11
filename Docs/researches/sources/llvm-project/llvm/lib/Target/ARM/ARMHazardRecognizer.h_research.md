# Research: sources/llvm-project/llvm/lib/Target/ARM/ARMHazardRecognizer.h

Source group: `group-006476-809e6f2f746f`
Grouped report: `Docs/researches/groups/group-006476-809e6f2f746f_research.md`

## `sources/llvm-project/llvm/lib/Target/ARM/ARMHazardRecognizer.h`
Purpose: declares the ARM hazard recognizers used by machine scheduling.

Important symbols/configuration:
- `ARMHazardRecognizerFPMLx`: stores `LastMI` and `FpMLxStalls`, overrides the standard recognizer lifecycle (`getHazardType`, `Reset`, `EmitInstruction`, `AdvanceCycle`, `RecedeCycle`).
- `ARMBankConflictHazardRecognizer`: stores recent memory accesses, `MachineFunction`, `DataLayout`, `DataMask`, and `AssumeITCMBankConflict`; exposes the same lifecycle plus private `CheckOffsets`.

Dependencies:
- Pulls in `ARMBaseInstrInfo.h` and generic scheduling APIs.
- Forward declares `DataLayout`, `MachineFunction`, `MachineInstr`, `ScheduleDAG`.

Integration role:
- Provides the target-specific recognizer types that ARM subtarget/scheduler code can instantiate with per-CPU bank-conflict parameters.
- Encapsulates hazard state so scheduling can ask for “hazard/no hazard” without embedding ARM-specific logic elsewhere.

Risks:
- Interface is minimal, so most limitations are not visible from the declaration; consumers must rely on implementation details for supported hazard scope.
- `CheckOffsets` takes `unsigned` even though stored offsets are `int64_t`, so sign/width assumptions are hidden at interface level.

Study notes:
- Treat this header as a map of state held across scheduling cycles.
- The constructor signature of `ARMBankConflictHazardRecognizer` shows the expected integration point: scheduler DAG plus CPU-provided bank-conflict parameters.
