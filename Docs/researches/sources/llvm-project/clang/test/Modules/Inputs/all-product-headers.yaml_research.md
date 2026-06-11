# Research: sources/llvm-project/clang/test/Modules/Inputs/all-product-headers.yaml

Source group: `group-005837-b2d8e800bf38`
Grouped report: `Docs/researches/groups/group-005837-b2d8e800bf38_research.md`

## `sources/llvm-project/clang/test/Modules/Inputs/all-product-headers.yaml`
VFS overlay YAML mapping framework private headers and modulemaps from build outputs to source locations. Important config: case-insensitive roots, `external-contents` paths. Role is product-header/modulemap path virtualization. Risk/study: YAML syntax and path commas are crucial.
