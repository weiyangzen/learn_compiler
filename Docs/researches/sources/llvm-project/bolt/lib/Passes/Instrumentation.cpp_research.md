# Research: sources/llvm-project/bolt/lib/Passes/Instrumentation.cpp

## Purpose

`Instrumentation.cpp` implements BOLT's instrumentation pass for producing runtime profile data from an instrumented binary. It inserts counter increments on selected CFG edges, leaf nodes, direct calls when required, and indirect calls/tail calls, while also building descriptor tables and injected helper functions consumed by `InstrumentationRuntimeLibrary`.

## Important APIs/Data Structures

The pass revolves around `Instrumentation::instrumentFunction`, `runOnFunctions`, `createAuxiliaryFunctions`, and `setupRuntimeLibrary`. Metadata builders include `getFunctionNameIndex`, `createCallDescription`, `createIndCallDescription`, `createIndCallTargetDescription`, `createEdgeDescription`, and `createLeafNodeDescription`. Code-insertion helpers include `createInstrumentationSnippet`, `instrumentLeafNode`, `instrumentIndirectTarget`, and `instrumentOneTarget`.

The pass writes a `Summary` object containing counters, a string table, function descriptors, call descriptors, edge descriptors, leaf-node descriptors, indirect callsite descriptors, indirect target descriptors, and runtime function pointers. It uses split worklists for critical edge splitting and a spanning-tree set to avoid instrumenting inferable edges.

Options configure profile output and instrumentation policy: `instrumentation-file`, `instrumentation-binpath`, `instrumentation-file-append-pid`, `conservative-instrumentation`, allocator size, sleep/dump behavior, fork waiting, function filters, hot-only instrumentation, and `instrument-calls`.

## Control Flow

`runOnFunctions` rejects BTI-enabled binaries, registers `.bolt.instr.counters` and `.bolt.instr.tables`, creates symbols for indirect-call counter functions, and injects auxiliary helper functions. It optionally reads a function-name filter file, then runs `instrumentFunction` over simple, non-ignored, selected functions using a unique allocator ID.

`instrumentFunction` skips unknown control-flow functions, a Mach-O global init helper, and unsafe AArch64 exclusive-memory-operation regions. It creates a `FunctionDescription`, disambiguates jump tables, deletes conservative edges, assigns basic-block IDs, and builds a DFS spanning tree unless conservative mode is active. Spanning-tree edges are described but not instrumented, because their counts can be solved from flow equations.

The function then determines whether it is a leaf and which blocks contain invokes. It scans each instruction with an input offset. Direct calls produce call descriptors and, when required, counters. Direct branches, jump tables, indirect branches, and fallthroughs produce edge descriptors and counters unless the edge is in the spanning tree. Counters can be inserted before a call, at the start of a single-predecessor target block, before a one-successor branch, or in a newly split critical-edge block. Indirect calls are rewritten through instrumented handler code and get indirect callsite descriptors.

After scanning, non-conservative mode instruments spanning-tree leaves. It then splits queued critical edges, inserts counter snippets into the new blocks, clears the temporary edge set, performs Mach-O entry/fini patching when needed, and finally configures the runtime library with the completed summary.

## Dependencies

This file includes `Instrumentation.h`, `ParallelUtilities.h`, `InstrumentationRuntimeLibrary.h`, `CommandLineOpts.h`, `Utils.h`, `StringSet`, `RWMutex`, and standard file/queue/stack headers. It relies on `BinaryContext`, `BinaryFunction`, `BinaryBasicBlock`, `MCPlusBuilder`, `BinarySection`, injected function creation, runtime-library access, target-specific instrumentation snippets, and command-line verbosity.

## Integration Points

Instrumentation integrates with section registration, injected binary functions, runtime-library summary handoff, call/edge profile descriptor emission, and platform-specific startup/finalization hooks. For ELF it creates start/fini trampolines and AArch64 counter increment helpers. For Mach-O it patches setup/fini calls into known entry/global-init locations. It also interacts with jump-table disambiguation and conservative-edge deletion before instrumentation.

## Risks

Counter placement is correctness-sensitive around critical edges, fallthroughs, jump tables, invokes, and indirect calls. The spanning-tree optimization reduces overhead but requires descriptor consistency so missing edge counts can be inferred later. AArch64 exclusive load/store sequences are skipped to avoid inserting memory accesses between exclusive operations. BTI binaries are rejected because helper functions introduce indirect branches whose targets cannot be patched cleanly at creation time. Parallel execution is forced sequential, and shared summary mutation still uses locks in selected places.

## Test/Build Signals

Expected output includes counts for indirect call descriptors, indirect target descriptors, function descriptors, branch counters, spanning-tree leaf counters, direct call counters, total counters, counter bytes, string-table bytes, descriptor bytes, and profile output path. Tests should check function filters, hot-only filtering, conservative versus spanning-tree instrumentation, critical edge splitting, indirect call/tail-call handler insertion, AArch64 exclusive-operation skipping, BTI rejection, ELF helper creation, Mach-O setup/fini handling, and runtime-library summary installation.

