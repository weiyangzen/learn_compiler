# Research: sources/llvm-project/lldb/packages/Python/lldbsuite/test/builders/darwin.py

## Purpose
`darwin.py` customizes the generic LLDB test builder for Darwin and Apple embedded/simulator targets.

## Important APIs/Data Structures
`TRIPLE_RE` parses architecture, vendor, OS name/version, and environment from a target triple. `split_triple(triple)` returns regex groups or all `None`. `BuilderDarwin` overrides `getExtraMakeArgs`, `getArchCFlags`, and `_getDebugInfoArgs`.

## Control Flow
`getExtraMakeArgs` adds `DSYMUTIL`, private framework include flags for internal SDKs, and a `CODESIGN` command with the correct entitlements plist based on parsed OS and simulator environment. `getArchCFlags` emits `ARCH_CFLAGS=-mtargetos=<os><version>` when the triple contains an Apple OS version. `_getDebugInfoArgs` maps `dsym` to `MAKE_DSYM=YES` and delegates other formats to the base builder.

## Dependencies
It imports `re`, `os`, `subprocess`, `Builder`, `configuration`, and `lldbutil`. `subprocess` is not used directly in this file.

## Integration Points
The class is selected by `builders.get_builder` for Apple-family platforms. It integrates with LLDB test makefiles, Xcode SDK discovery through `lldbutil.get_xcode_sdk_root`, and entitlements files under the test `make` directory.

## Risks
Triple parsing is intentionally narrow and can fail for unusual target triples. Incorrect entitlement selection can cause signing or launch failures. Internal SDK handling assumes private framework layout under the SDK root.

## Test/Build Signals
Signals include Darwin test binaries being signed successfully, dSYM builds respecting `dsymutil`, simulator targets using simulator entitlements, and `ARCH_CFLAGS` matching deployment target syntax.
