# Research: sources/llvm-project/clang/test/Preprocessor/is_target_variant.c

Source group: `group-006026-0ed4b7b61728`
Grouped report: `Docs/researches/groups/group-006026-0ed4b7b61728_research.md`

## `sources/llvm-project/clang/test/Preprocessor/is_target_variant.c`
- Purpose: validates Darwin target-variant builtins for plain macOS, iOS, Catalyst, and zippered builds.
- Important configuration: uses `-darwin-target-variant-triple arm64-apple-ios-macabi` for the zippered case and preprocessor defines `MAC`, `IOS`, `CATALYST`, `ZIPPERED`; checks both `__is_target_variant_os/environment` and primary `__is_target_os/environment`.
- Integration role / risks / study notes: encodes subtle policy: non-zippered builds expose no variant, Catalyst sets primary environment `macabi`, and zippered builds expose variant `ios` + `macabi` without making the primary environment `macabi`.
