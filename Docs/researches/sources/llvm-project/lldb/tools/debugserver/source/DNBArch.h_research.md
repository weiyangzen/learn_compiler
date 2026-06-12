# Research: sources/llvm-project/lldb/tools/debugserver/source/DNBArch.h

## Purpose

`DNBArch.h` defines debugserver's architecture plugin protocol. It abstracts register access, breakpoint opcodes, hardware breakpoint/watchpoint support, single-step state, and architecture-specific thread behavior behind `DNBArchProtocol`.

## Important APIs and Data Structures

- `DNBArchPluginInfo` stores a CPU type and callbacks for creating an architecture instance, returning register-set info, and returning breakpoint opcodes.
- `DNBArchProtocol` declares static plugin registry APIs and virtual per-thread architecture operations.
- Core virtual methods include register get/set/context/save/restore, kernel register state synchronization, `GetPC`, `SetPC`, `GetSP`, `ThreadWillResume`, and `ThreadDidStop`.
- Hardware methods include supported breakpoint/watchpoint counts, enable/disable operations, hit detection, and transactional hooks.

## Control Flow

Consumers register plugins through `RegisterArchPlugin`, select a CPU type with `SetArchitecture`, and then create per-thread protocol objects with `Create`. Static query functions route register and breakpoint-opcode requests to the selected plugin. Concrete architecture classes implement the virtual methods included at the bottom of the header for x86_64 and arm64.

## Dependencies

The header depends on `DNBDefs.h`, Mach headers, `MachException`, `MachThread`, and architecture implementation headers under `MacOSX/arm64` and `MacOSX/x86_64`.

## Integration Points

`DNB.cpp` calls architecture initialization and selection, while `MachThread` uses `DNBArchProtocol` instances to read/write registers and configure hardware breakpoints/watchpoints. Register metadata returned here feeds debugserver's remote protocol register descriptions.

## Risks

The selected architecture is global, so debugserver's one-debuggee assumption is important. Hardware breakpoint/watchpoint defaults return unsupported values, so concrete implementations must override all needed behavior. Including concrete architecture headers from this protocol header creates tight coupling and longer rebuild surfaces.

## Test and Build Signals

Signals include architecture plugins registering during `DNBInitialize`, non-null register-set info for selected CPU types, correct breakpoint opcode bytes, register read/write tests, single-step tests, and hardware breakpoint/watchpoint tests on supported hardware.
