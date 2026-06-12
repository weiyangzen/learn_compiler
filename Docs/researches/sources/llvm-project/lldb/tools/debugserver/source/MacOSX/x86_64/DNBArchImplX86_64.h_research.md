# Research: sources/llvm-project/lldb/tools/debugserver/source/MacOSX/x86_64/DNBArchImplX86_64.h

## Purpose

This header declares the x86_64 debugserver architecture implementation. It defines the public `DNBArchProtocol` override surface, the Mach register-state aliases used internally, cached register context storage, register-set metadata hooks, and helper APIs for single stepping, hardware breakpoints, and hardware watchpoints.

## Important APIs and Data Structures

- `DNBArchImplX86_64` derives from `DNBArchProtocol` and overrides register value access, full register context access, save/restore, PC/SP helpers, resume/stop hooks, exception notification, and hardware breakpoint/watchpoint operations.
- Type aliases map local names to Mach x86_64 state structs: `GPR`, `FPU`, `EXC`, `AVX`, `AVX512F`, and `DBG`.
- Static register metadata arrays and counters describe GPR, FPU without AVX, FPU with AVX, FPU with AVX512F, exception registers, and register-set groupings.
- `RegisterSet` enumerates logical sets: all, GPR, FPU, EXC, and DBG. `RegisterSetWordSize` computes Mach word counts from struct sizes.
- `Context` groups all register state into one cached object, with a union for non-AVX, AVX, and AVX512F floating/vector states.
- `State` stores `Context`, per-register-set read/write `kern_return_t` values, and `hasFullGPRState`; its methods centralize validity/error tracking.
- `m_2pc_dbg_checkpoint` and `m_2pc_trans_state` support transactional debug-register changes for hardware points. `m_saved_register_states` maps generated save IDs to saved `Context` snapshots.

## Control Flow

The constructor stores a `MachThread` pointer, initializes cached state, marks the hardware-point transaction as done, and starts with an empty save-state map. Higher-level code calls protocol methods, which delegate to protected helpers such as `GetGPRState`, `SetFPUState`, and `EnableHardwareSingleStep`. Static callbacks (`Create`, `SoftwareBreakpointOpcode`, `GetRegisterSetInfo`) are registered during initialization and let the generic architecture layer instantiate and query this backend without knowing the class internals.

## Dependencies

The declaration is compiled only on `__i386__` or `__x86_64__`. It depends on `DNBArch.h` for the protocol and register metadata types, `MachRegisterStatesX86_64.h` for Mach-compatible x86_64 state structs and flavor constants, `<map>` for saved register states, and forward-declared `MachThread` for thread ownership.

## Integration Points

This class is the x86_64 specialization plugged into `DNBArchProtocol`. `MachThread` owns or references instances to satisfy register and control operations for a debugged thread. The static register tables declared here back client-visible register enumeration. Hardware point methods integrate with the broader debugserver breakpoint/watchpoint protocol through indices, `nub_addr_t`, `nub_size_t`, and `INVALID_NUB_HW_INDEX` conventions inherited from DNB types.

## Risks

- `State::GetError(e_regSetALL, ...)` ORs GPR, FPU, and EXC errors but excludes DBG, so all-register validity does not represent debug-register validity.
- `State::hasFullGPRState` is not initialized in the constructor body shown here; correctness depends on the first GPR read setting it before full-only fields are used.
- The FPU union requires all readers and writers to select the same active layout as the detected CPU/register flavor.
- Register word-size constants derive from struct sizes; any struct packing mismatch changes Mach counts.
- The transaction-state comment contains a spelling issue and encodes states as raw `uint32_t`, so invalid values are only detected by runtime checks in the implementation.

## Test and Build Signals

Build coverage is architecture-gated and requires x86_64 Mach register type definitions. Tests should cover protocol dispatch through `DNBArchProtocol`, register-state validity transitions, save/restore IDs, and hardware-point transaction rollback. Header-level compatibility is especially sensitive to structure size changes because Mach `thread_get_state` counts are computed here.
