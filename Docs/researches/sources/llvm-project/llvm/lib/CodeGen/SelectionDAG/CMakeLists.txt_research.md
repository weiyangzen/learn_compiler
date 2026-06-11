# Research: sources/llvm-project/llvm/lib/CodeGen/SelectionDAG/CMakeLists.txt

Source group: `group-006303-2693f447c202`
Grouped report: `Docs/researches/groups/group-006303-2693f447c202_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/SelectionDAG/CMakeLists.txt`

Purpose: CMake definition for the `LLVMSelectionDAG` component library, collecting the SelectionDAG-based instruction selection, legalization, scheduling, and lowering sources into one LLVM codegen library.

Important symbols/configuration:
- `add_llvm_component_library(LLVMSelectionDAG ...)` declares the component.
- Source list includes major SelectionDAG pipeline pieces:
  - DAG construction/lowering: `SelectionDAGBuilder.cpp`, `SelectionDAG.cpp`, `FunctionLoweringInfo.cpp`, `TargetLowering.cpp`
  - legalization: `LegalizeDAG.cpp`, `LegalizeTypes*.cpp`, `LegalizeVector*.cpp`, `LegalizeFloatTypes.cpp`, `LegalizeIntegerTypes.cpp`
  - scheduling/emission: `ScheduleDAG*.cpp`, `InstrEmitter.cpp`, `ResourcePriorityQueue.cpp`
  - selector/frontends/tools: `FastISel.cpp`, `SelectionDAGISel.cpp`, `SelectionDAGDumper.cpp`, `SelectionDAGPrinter.cpp`
- `DEPENDS intrinsics_gen`: this library build requires generated intrinsic declarations/metadata.

Dependencies:
- `LINK_COMPONENTS` pulls in LLVM subsystems needed by SelectionDAG: `Analysis`, `CodeGen`, `CodeGenTypes`, `Core`, `MC`, `Support`, `Target`, `TargetParser`, `TransformUtils`.

Integration role:
- This file is the build-system entry point that assembles SelectionDAG into a reusable LLVM component library.
- It encodes module boundaries: SelectionDAG is not standalone; it links against generic codegen, target description, MC, and transform support layers.

Risks:
- Build fragility is mostly dependency/list maintenance: missing a source file or link component will fail compilation/linking or silently omit functionality.
- `intrinsics_gen` is an ABI/build-order dependency; generation issues will block this component.

Study notes:
- Treat this file as a subsystem map: the filenames show the SelectionDAG pipeline stages and major extension points.
- For repository navigation, this list is a practical reading order from DAG building, through legalization, to scheduling and final instruction selection.
