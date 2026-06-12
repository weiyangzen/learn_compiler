# Research: sources/llvm-project/lldb/scripts/framework-header-fix.py

## Purpose
This script rewrites LLDB or LLDBRPC header includes while copying headers into framework layouts. It converts local/project includes into framework-style angle includes and can run `unifdef` to remove guarded sections such as SWIG-only declarations.

## Important APIs/data structures
`modify_main_includes` converts `#include "lldb/API/Name.h"` or `#include "lldb/Name.h"` to `#include <LLDB/Name.h>`. `modify_rpc_includes` converts local RPC headers and `lldb-rpc/common` includes to `#include <LLDBRPC/Name.h>`. `remove_guards` locates and invokes `unifdef`. Regex constants drive include matching.

## Control flow
`main` parses framework kind, input/output paths, optional `unifdef` path, and guard names. It ensures the output directory exists, chooses main or RPC include rewriting, writes the output header, then optionally runs `unifdef` with `-U<guard>` arguments against the generated file.

## Dependencies
The script uses standard `argparse`, `os`, `re`, `shutil`, `subprocess`, and `sys`. When guard removal is requested, it depends on an `unifdef` executable either from CMake-provided path or `PATH`.

## Integration points
`source/API/CMakeLists.txt` invokes this script when `LLDB_BUILD_FRAMEWORK` is enabled to fix up staged public headers for `LLDB.framework`. RPC framework packaging can use the `lldb_rpc` mode.

## Risks
Regex replacement can overmatch broad include strings, especially local RPC includes. If `unifdef` is absent and guards are requested, the script exits after printing an error. It creates parent directories but does not validate that required command-line options are non-null before string conversion.

## Test/build signals
Signals include framework headers containing only framework-style includes and successful compilation/import of the produced framework. Focused tests can compare rewritten headers and verify `unifdef` guard removal behavior.
