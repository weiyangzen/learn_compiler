# Research: sources/llvm-project/lldb/test/Shell/helper/build.py

## Purpose
Command-line build wrapper used by LLDB shell tests to compile and link small test programs across compilers, architectures, sysroots, and platform-specific toolchains.

## Important APIs/Data Structures
Defines argument parsing for architecture, compiler selection, libraries, tools, Objective-C/GNUstep, sysroot, output, mode, and extra flags. Important structures include `Builder`, compiler-specific builder subclasses, helper functions such as `find_executable`, `find_toolchain`, `format_text`, and environment printing.

## Control Flow
The script rejects import, parses CLI options, locates the requested compiler/toolchain, selects a builder implementation, computes object/output names, constructs compile and link commands, prints environment/commands when requested, and executes subprocesses with signal/error handling.

## Dependencies
Uses Python standard modules `argparse`, `os`, `platform`, `shutil`, `signal`, `subprocess`, and `sys`; on Windows it imports `winreg`. It depends on external compilers/linkers selected by the parent lit substitutions.

## Integration Points
Provides the `%build` substitution used throughout LLDB shell tests, normalizing build behavior for clang, clang-cl, MSVC, gcc, Objective-C, and platform-specific link modes.

## Risks
Command-line quoting, Windows path handling, compiler discovery, and mode-specific flag ordering are high-risk areas. A change here affects many shell tests, so backwards-compatible options matter.

## Test/Build Signals
It has no FileCheck lines itself; signals are successful subprocess exit codes and correct artifacts consumed by tests that invoke `%build`.
