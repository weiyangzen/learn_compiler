# Research: sources/llvm-project/llvm/lib/Target/ARM/ARMSubtarget.cpp

Source group: `group-006485-bda692487d70`
Grouped report: `Docs/researches/groups/group-006485-bda692487d70_research.md`

## `sources/llvm-project/llvm/lib/Target/ARM/ARMSubtarget.cpp`
- Implements ARM subtarget construction and per-target/per-function policy: hidden flags (`arm-use-mulops`, IT-mode selection, `arm-force-fast-isel`), creation of frame lowering/instr info/GlobalISel helpers, and custom libcall lowering for Mach-O Thumb+VFP configurations.
- `initSubtargetFeatures` is the center of gravity: it derives default CPUs from the triple, parses architecture features, selects `SchedModel` and itineraries, sets stack alignment and tail-call support, configures execute-only / `movt` / R9 reservation / MVE defaults, and applies per-family scheduling tweaks like `LdStMultipleTiming`, `PreISelOperandLatencyAdjustment`, and `PartialUpdateClearance`.
- The integration role is “policy hub” for most of the ARM backend; risks are that behavior depends on a mix of triple, ABI, feature bits, hidden flags, and function attributes, so CPU string alone does not explain codegen decisions.
