# Research: sources/llvm-project/llvm/include/llvm/IR/VPIntrinsics.def

Source group: `group-006219-d7d5974b9d7c`
Grouped report: `Docs/researches/groups/group-006219-d7d5974b9d7c_research.md`

## `sources/llvm-project/llvm/include/llvm/IR/VPIntrinsics.def`
- Purpose: X-macro registry of vector-predication intrinsics and their SelectionDAG mappings/properties.
- Important symbols: registration macros such as `BEGIN_REGISTER_VP_INTRINSIC`, `BEGIN_REGISTER_VP_SDNODE`, `HELPER_MAP_VPID_TO_VPSD`, property macros like `VP_PROPERTY_FUNCTIONAL_OPC`, `VP_PROPERTY_FUNCTIONAL_INTRINSIC`, `VP_PROPERTY_CONSTRAINEDFP`, `VP_PROPERTY_NO_FUNCTIONAL`, `VP_PROPERTY_BINARYOP`; entries cover arithmetic, casts, compares, memory ops, reductions, shuffles.
- Dependencies/integration: designed for multi-include expansion by TableGen/IR/SelectionDAG-related code; carries mask and explicit-vector-length operand positions, plus legalization positions for SDNodes.
- Risks/study notes: no include guard is intentional; consumers must define the right macros before inclusion; some intrinsics map to multiple SDNodes (`vp_ctlz`, `vp_reduce_fadd`), and some have no scalar/non-VP functional equivalent, so downstream assumptions must follow the property macros exactly.
