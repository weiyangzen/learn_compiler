# Research: sources/llvm-project/llvm/lib/ExecutionEngine/Orc/Debugging/DebuggerSupportPlugin.cpp

Source group: `group-006334-c5c339a9c33f`
Grouped report: `Docs/researches/groups/group-006334-c5c339a9c33f_research.md`

## `sources/llvm-project/llvm/lib/ExecutionEngine/Orc/Debugging/DebuggerSupportPlugin.cpp`
- Purpose: Implements MachO-specific debugger support by synthesizing a compact MachO debug object from a `LinkGraph` and registering it with the GDB JIT interface.
- Important symbols/configuration: `MachODebugObjectSynthesizerBase` preserves `__DWARF,*` sections; `MachODebugObjectSynthesizer<MachOTraits>` collects debug and allocatable non-debug sections, builds a MachO object with stabs and DWARF payloads, emits it into a synthetic `__jitlink_synth_debug_object` section, and schedules a registration alloc action; `GDBJITDebugInfoRegistrationPlugin::Create` resolves the runtime registration symbol name with MachO underscore handling.
- Dependencies: `MachOBuilder`, `DWARFContext`, `DWARFDebugLine`, `LinkGraph` pass hooks, and executor wrapper-call infrastructure.
- Integration role: Installs JITLink passes to preserve debug info pre-prune, synthesize the debug object post-prune, and register it post-fixup.
- Risks: Only MachO graphs are handled here; supported architectures are limited to `x86_64` and `aarch64`; debug section synthesis assumes specific section naming conventions and single-block debug sections during completion.
- Study notes: The file shows a full plugin pattern: scan graph, preserve needed data, synthesize auxiliary object, then attach alloc actions. It is a good reference for custom JITLink metadata plugins.
