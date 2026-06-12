# Research: sources/icecream/client/client.h

## Purpose

This header is the shared contract for the Icecream client-side compilation pipeline. It gathers the cross-module declarations needed by argument analysis, preprocessing, local execution, remote execution, recursion safeguards, and client-specific exceptions.

## Important APIs/data structures

Important declarations include `remote_daemon`, `get_absfilename`, `enum RunFlags`, `analyse_argv`, `call_cpp`, `build_local`, `find_compiler`, `compiler_is_clang`, `compiler_only_rewrite_includes`, `compiler_path_lookup`, `clang_get_default_target`, `compiler_get_arch_flags`, `build_remote`, `dcc_increment_safeguard`, `dcc_recursion_safeguard`, `parse_icecc_version`, and the exception types `client_error` and `remote_error`. The file also defines `SafeguardMaxLevel` and `enum SafeguardStep`.

## Control flow

The header itself is declarative, but it sketches the intended control flow of the client stack: analyze the argv into a `CompileJob`, preprocess if needed, build locally or remotely, and enforce recursion safeguards around compiler invocation.

## Dependencies

It depends on service-layer headers such as `<job.h>` and `<comm.h>`, system resource headers, and local support headers `exitcode.h`, `logging.h`, and `util.h`.

## Integration points

Every listed Icecream client source file in this work item includes or is referenced by this header. `client/Makefile.am` builds those sources together into `libclient.a`, so this file is the principal internal ABI surface for the client library.

## Risks

Because it centralizes cross-module declarations, drift here can break several compilation units at once. The many forward-looking helper declarations also make it easy to assume guarantees that are actually implemented elsewhere.

## Test/build signals

The main signal is successful compilation of all client modules that include it. Higher-level runtime validation is indirect through the CI and test targets defined in the listed build files.
