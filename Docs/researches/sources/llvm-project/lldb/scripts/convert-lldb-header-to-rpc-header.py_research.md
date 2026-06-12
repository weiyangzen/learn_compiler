# Research: sources/llvm-project/lldb/scripts/convert-lldb-header-to-rpc-header.py

## Purpose
This script converts common LLDB headers into LLDB RPC-flavored headers. It rewrites include guards, version macros, local include names, and namespace references from LLDB naming to RPC naming.

## Important APIs/data structures
The script is built around compiled regex constants: include removal, LLDB/API guard rewrites, version macro rewrites, local include rewrites, namespace definition rewrites, and `lldb::` namespace usage rewrites. The only function is `main`, which parses input/output paths, reads the full input file, transforms a string buffer, and writes the output.

## Control flow
`main` reads the input header into `file_buffer`, removes `lldb-forward.h` and `lldb-versioning.h` includes, rewrites `LLDB_LLDB_` guards to `LLDB_RPC_`, rewrites `LLDB_API_` guards to `LLDB_RPC_API_`, converts version macros to `LLDB_RPC_*`, rewrites local `lldb/lldb-` includes to `lldb-rpc-`, changes namespace definitions to `lldb_rpc`, replaces `lldb::` with `lldb_rpc::`, then writes the transformed buffer.

## Dependencies
It uses standard `argparse`, `os`, and `re`. There are no project imports.

## Integration points
This script is used by LLDB RPC header generation/build flows that start from existing LLDB public/common headers. Its output is intended to be consumed by RPC framework or header packaging steps.

## Risks
The transformations are regex-based over the whole file and can rewrite unintended text if matching patterns appear in comments or unusual contexts. Iterating over matches while repeatedly applying `re.sub(match.group(), ...)` can affect duplicate text globally. Namespace spelling `lldb_rpc` is assumed consistently for both definition and use.

## Test/build signals
Validation is generated RPC headers compiling and containing expected guards, macros, includes, and namespace names. A focused test can feed a small header with each supported pattern and diff the output.
