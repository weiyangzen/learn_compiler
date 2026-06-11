# Research: sources/llvm-project/clang/include/clang/Driver/Action.h

Source group: `group-004800-93771277d7f9`
Grouped report: `Docs/researches/groups/group-004800-93771277d7f9_research.md`

## `sources/llvm-project/clang/include/clang/Driver/Action.h`
- Purpose: defines the driver’s abstract compilation graph nodes and concrete action subclasses for input, offloading, and job phases.
- Important symbols: base `Action` stores `ActionClass`, output `types::ID`, inputs, collapse legality, and offload metadata; `InputAction`, `BindArchAction`, `OffloadAction`, and many `JobAction` subclasses model preprocess/compile/link/etc. `OffloadAction::DeviceDependences` and `HostDependence` encode host-device fanout.
- Dependencies/integration: central to the driver pipeline; `Compilation` owns actions, `Driver` builds them, and `ToolChain/Tool` later lower them into `Command`s.
- Risks: offloading metadata propagation is stateful and easy to misuse; collapse legality affects shared subgraphs; several APIs assume specific structural properties (`getSingleDeviceDependence`, host existence).
- Study notes: learn this file together with `Phases.h`, `Types.h`, and `Compilation.h`; it is the driver’s intermediate representation.
