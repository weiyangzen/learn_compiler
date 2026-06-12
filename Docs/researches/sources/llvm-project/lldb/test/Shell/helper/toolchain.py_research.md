# Research: sources/llvm-project/lldb/test/Shell/helper/toolchain.py

## Purpose
Lit helper module that configures LLDB shell-test substitutions, platform setup, and command wrappers.

## Important APIs/Data Structures
Defines `_get_lldb_init_path`, `_disallow`, `get_lldb_args`, `ShTestLldb`, `use_lldb_substitutions`, `_use_msvc_substitutions`, and `use_support_substitutions`. It imports lit utilities, LLVM substitution helpers, and platform/path modules.

## Control Flow
Lit imports the module, creates an `ShTestLldb` format, installs guarded substitutions for LLDB tools, configures remote platform working directories when needed, disallows raw tool names, and sets support/build substitutions for shell tests.

## Dependencies
Depends on Python modules `os`, `itertools`, `platform`, `re`, `subprocess`, `sys`, `posixpath`, plus `lit.util`, `lit.formats.ShTest`, `lit.llvm.llvm_config`, `FindTool`, and `ToolSubst`.

## Integration Points
This is a central integration layer between LLVM lit, LLDB executables, remote platform support, and helper scripts such as `build.py`.

## Risks
Substitution regexes and remote path rewriting can break large test areas. Raw-tool disallow rules are intentionally strict, and Windows path length warnings are handled here.

## Test/Build Signals
No local RUN lines; success is measured by lit being able to configure and execute LLDB shell tests with the expected `%lldb`, `%build`, and support substitutions.
