# Research: sources/linux/arch/mips/include/asm/sn/launch.h

## Purpose
This header defines the SGI SN slave-launch protocol used by one processor to ask another local CPU to run a function out of the launch loop.

## Important APIs/Data Structures
The key data structure is `launch_t`, which stores a magic, busy flag, function pointer, complement of that pointer, call parameter, stack pointer, global pointer, and exception-handler pointers, padded to a fixed size. The header also defines assembly offsets, launch-state constants, typedefs `launch_state_t` and `launch_proc_t`, and PROM entry-point macros `LAUNCH_SLAVE`, `LAUNCH_WAIT`, `LAUNCH_POLL`, `LAUNCH_LOOP`, and `LAUNCH_FLASH`.

## Control Flow
The comments spell out the full protocol: the master fills the target CPU’s launch structure, triggers an interrupt, the slave verifies the complemented address, marks itself busy, calls the requested function, and later clears busy when it returns to the slave loop. The PROM helper macros indicate three main master-side control paths: fire-and-forget launch, timed wait, and polling.

## Dependencies
The header depends on `asm/sn/types.h` and `asm/sn/addrs.h`, plus platform-specific PROM symbols such as `IP27PROM_LAUNCHSLAVE`, `IP27PROM_WAITSLAVE`, `IP27PROM_POLLSLAVE`, and related addresses defined elsewhere. `u64` is used directly in the call parameter and magic fields.

## Integration Points
Secondary CPU bring-up, low-level rendezvous operations, and firmware-assisted CPU control paths on SGI SN systems integrate through this protocol. `sn0/kldir.h` defines the fixed low-memory launch area, so these two headers fit together directly.

## Risks
This is low-level cross-CPU control with a hand-rolled integrity check based on the one’s complement of the call address. Any layout or state-machine mistake can cause a secondary CPU to jump to the wrong code or stay stuck busy. The fixed-size/padded structure also suggests firmware and assembly consumers depend on exact offsets.

## Test/Build Signals
Build signal: successful compilation of PROM-facing launch code and any assembly using the published offsets. Runtime signals are reliable slave-loop launches, accurate busy-state transitions, and successful wait/poll completion on target CPUs.
