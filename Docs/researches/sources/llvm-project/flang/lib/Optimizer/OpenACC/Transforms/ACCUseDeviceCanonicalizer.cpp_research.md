# Research: sources/llvm-project/flang/lib/Optimizer/OpenACC/Transforms/ACCUseDeviceCanonicalizer.cpp

## Purpose
This pass canonicalizes OpenACC `use_device` clauses in `acc.host_data` regions so runtime calls operate on raw host pointers while code inside the host-data region receives descriptors rebuilt with device base addresses. It also removes unused `acc.use_device` operands.

## Important APIs and Data Structures
- `ACCUseDeviceCanonicalizer` derives from generated `ACCUseDeviceCanonicalizerBase`.
- `UseDeviceHostDataHoisting` is a greedy rewrite pattern on `acc::HostDataOp`.
- `hoistRefToBox` handles `fir.ref<fir.box<...>>` operands by loading the box, extracting `fir.box_addr`, creating a new `acc.use_device`, and storing a descriptor with the device pointer in a new alloca.
- `hoistBox` handles direct `fir.box<...>` operands by extracting a raw pointer and creating a replacement descriptor in the host-data region.
- `createNewUseDeviceOp` preserves attributes and operands from the original `acc.use_device`.

## Control Flow
The pattern classifies every host-data data operand. Unused `acc.use_device` results, where host_data is the only user, are removed from the operand list and erased. Remaining use-device operations with box-address or box types are hoisted: a raw pointer is extracted before the host-data op, a replacement `acc.use_device` is inserted, the host-data operand list is updated, and uses inside the host-data region are replaced with either a new descriptor value or memory location holding that descriptor.

The pass applies the pattern greedily with top-down traversal and region simplification disabled, preserving region structure while allowing repeated canonicalization.

## Dependencies
The pass depends on FIR descriptor builder utilities, FIR box/load/store/alloca operations, OpenACC host-data/use-device operations, MLIR pattern rewriting, and the greedy rewrite driver.

## Integration Points
It prepares OpenACC host-data regions for later lowering by ensuring device address lookup is performed on an actual pointer rather than a Fortran descriptor. It integrates with FIR descriptor construction through `fir::factory::getDescriptorWithNewBaseAddress`.

## Risks
The supported type set is documented and incomplete: assumed-rank arrays, composite variables, array elements, members, and common blocks are not handled. The code has explicit guards to avoid reprocessing `use_device` operations already based on `fir.box_addr`; missing guards could cause rewrite loops. Replacement must update only users inside the host-data region while preserving other uses. The pattern asserts host-data has used operands, so empty or fully removable operand lists would need care.

## Test and Build Signals
The pass builds in `FIROpenACCTransforms`. Tests should cover direct box operands, references to boxes, unused use-device removal, attribute preservation on new `acc.use_device`, idempotence under greedy application, and unsupported shapes remaining unchanged or diagnosed elsewhere.
