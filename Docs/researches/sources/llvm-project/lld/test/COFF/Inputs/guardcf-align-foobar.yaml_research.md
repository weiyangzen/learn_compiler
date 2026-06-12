# Research: sources/llvm-project/lld/test/COFF/Inputs/guardcf-align-foobar.yaml

## Purpose
Creates an AMD64 COFF object with two executable sections, `.text.foo` and `.text.bar`, and exported symbols `foo` and `bar`. It is tailored for Control Flow Guard tests that care about function table entries and alignment.

## Important APIs/Data Structures
Uses `!COFF`, two code sections with `IMAGE_SCN_CNT_CODE`, `IMAGE_SCN_MEM_EXECUTE`, and `IMAGE_SCN_MEM_READ`, plus external symbols `foo` and `bar` tied to distinct section numbers.

## Control Flow
yaml2obj creates separate code contributions; lld places them into the output text area and, in guard-cf tests, may include their addresses in guard function ID tables. The separate sections make alignment/order observable.

## Dependencies
Depends on COFF YAML object creation, AMD64 machine type handling, and lld's `/guard:cf` function discovery/ordering logic.

## Integration Points
Feeds tests that link with guard-cf load config fixtures and inspect `__guard_fids_table`, function alignment, or symbol RVAs.

## Risks
Merging the sections or changing symbol section numbers would remove the alignment scenario. Empty-like section data can make tests sensitive to linker padding policy.

## Test/Build Signals
Checks should show `foo` and `bar` present as callable targets and guard function table entries aligned as expected.

