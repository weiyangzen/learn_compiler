# Research: sources/llvm-project/libcxx/test/std/input.output/filesystems/class.rec.dir.itr/rec.dir.itr.members/depth.pass.cpp

## Purpose
Tests `recursive_directory_iterator::depth` during recursive traversal.

## Important APIs/Data Structures
`recursive_directory_iterator::depth() const`, dereference, increment, `directory_options`, and fixture path sets.

## Control Flow
The test walks a known directory tree and checks that reported depth matches each entry's nesting level as traversal progresses.

## Dependencies
Depends on filesystem helpers, symlink support, type traits, assertions, and `test_macros.h`; skipped without filesystem support.

## Integration Points
Depth reporting is used by callers that need to format or limit recursive traversal.

## Risks
Incorrect depth updates around entering/leaving directories can break recursion control and user logic.

## Test/Build Signals
Runtime assertions confirm depth values for all visited entries.
