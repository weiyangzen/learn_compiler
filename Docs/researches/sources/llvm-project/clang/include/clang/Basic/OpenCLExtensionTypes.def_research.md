# Research: sources/llvm-project/clang/include/clang/Basic/OpenCLExtensionTypes.def

Source group: `group-004792-9dcd89835d6b`
Grouped report: `Docs/researches/groups/group-004792-9dcd89835d6b_research.md`

## `sources/llvm-project/clang/include/clang/Basic/OpenCLExtensionTypes.def`
- X-macro extension point for OpenCL builtin opaque extension types.
- Important content:
  - Base macro `EXT_OPAQUE_TYPE(Name, Id, Ext)`.
  - Helper macro `INTEL_SUBGROUP_AVC_TYPE` expands Intel AVC motion-estimation opaque types such as `intel_sub_group_avc_mce_payload_t`.
- Dependencies/configuration:
  - All listed types depend on the `cl_intel_device_side_avc_motion_estimation` extension string.
- Integration role:
  - Extends builtin type catalogs without hard-coding OpenCL extension types in multiple places.
- Risks:
  - Macro-contract file only; callers must define the right macro shape or nothing is emitted.
- Study notes:
  - These are opaque types, not normal scalar/vector builtin types.
