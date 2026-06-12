# Research: sources/linux/arch/powerpc/platforms/powernv/subcore-asm.S

## Purpose
This assembly file contains the low-level secondary-thread loop used during POWER8 core splitting. It moves non-master threads into real mode, waits for hardware split completion, restores required SPR state, and returns to virtual mode safely.

## Important APIs/Data Structures
- `_GLOBAL(split_core_secondary_loop)` is the only exported routine.
- It consumes a `u8 *state` pointer, shared with the C-side split-state machine in `subcore.c`.
- It uses `SYNC_STEP_REAL_MODE` from `subcore.h` to notify the master thread.

## Control Flow
The routine saves the current MSR, disables interrupts, clears IR/DR to build a real-mode MSR, and uses `rfid` to branch into a `real_mode` label. In real mode it snapshots SPRs that would become invalid or uninitialized across the split, including `LDBAR`, `PMMAR`, `PMCR`, `RPR`, and `SDR1`.

After a `sync`, it stores `SYNC_STEP_REAL_MODE` through the shared state byte so thread 0 knows this secondary is safe to split. It then polls `HID0` until either `HID0_POWER8_2LPARMODE` or `HID0_POWER8_4LPARMODE` appears, meaning the hardware split completed.

Once split, it initializes per-subcore SPRs such as `LPID`, `PCR`, and `HDEC`, restores the saved registers, programs `SRR0/SRR1` back to the original virtual-mode context, and uses a second `rfid` to return to the normal kernel flow.

## Dependencies
- PowerPC low-level assembly helpers and register definitions.
- HID0 and SPR semantics specific to POWER8 split-core mode.
- The C-side orchestration in `subcore.c`.

## Integration Points
- Called only from `split_core()` in `subcore.c` for non-zero threads in a core.
- Shares state with `struct split_state.step`.
- Encodes the sequencing contract that the C code waits on before modifying HID0.

## Risks
- This code assumes precise SPR save/restore requirements for split transitions; missing one would corrupt the newly created subcore context.
- Interrupts remain disabled throughout the transition, so any deviation in control flow is hard to recover from.
- The routine spins indefinitely until HID0 reflects the requested split.

## Test/Build Signals
- Built only for the PowerNV subcore path and used only on supported POWER8-family systems.
- Its single symbol is referenced from `subcore.h` under `CONFIG_SMP`.
- The explicit `rfid` transitions are a strong indicator this path is exercised only in privileged, low-level mode-switch code.
