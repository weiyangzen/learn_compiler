# Research: sources/llvm-project/clang/test/CodeGen/builtins-nvptx-mma.py

Source group: `group-005758-d425bb645330`
Grouped report: `Docs/researches/groups/group-005758-d425bb645330_research.md`

## `sources/llvm-project/clang/test/CodeGen/builtins-nvptx-mma.py`
- Purpose: generator script for the much larger NVPTX WMMA builtin test source; it enumerates valid builtin variants and emits both positive `FileCheck` cases and negative feature-gating checks.
- Important symbols/configuration: `MMAFrag` and `MMAOp` model fragment/type/geometry combinations; `make_mma_ops`, `make_ldst_ops`, `get_mma_ops`, and `get_ldst_ops` build the supported space. Feature logic lives in `is_geom_supported`, `is_type_supported`, `is_mma_variant_supported`, and `is_ldst_variant_supported`.
- Dependencies: Python stdlib only (`argparse`, `defaultdict`, `product`, `Template`). Global `ptx_version` and `gpu_arch` from CLI flags drive availability decisions.
- Integration role: encodes Clang/NVVM builtin naming rules (`get_builtin_prefix`, `get_ldst_builtin_name`, `get_mma_builtin_name`) and required PTX/SM thresholds, then prints a complete lit test source with conditional blocks and check prefixes.
- Risks/study notes: this file is the real specification for WMMA builtin coverage. Naming rules are irregular, especially TF32 load/store cases and layout encoding via `get_ilayout`; any target feature update must keep generator logic and emitted checks in sync.
