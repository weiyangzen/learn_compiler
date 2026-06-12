# Research: sources/llvm-project/libcxx/test/std/input.output/filesystems/class.path/path.member/path.modifiers/replace_extension.pass.cpp

## Purpose
Validates `std::filesystem::path::replace_extension`.

## Important APIs/Data Structures
`replace_extension(path const& = path())`, `extension`, `stem`, native observation, and allocation counters.

## Control Flow
The test replaces, adds, and removes extensions across filenames, dotfiles, empty extensions, and paths with directories.

## Dependencies
Depends on filesystem, strings, type traits, assertions, test iterators, and allocation counters.

## Integration Points
Builds on decomposition observers and is a common path mutation API for file naming.

## Risks
Leading-dot filenames, extension arguments with or without a dot, and empty replacements are frequent edge cases.

## Test/Build Signals
Runtime assertions confirm exact output paths after extension replacement.
