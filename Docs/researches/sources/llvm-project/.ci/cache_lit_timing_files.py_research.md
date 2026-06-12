# Research: sources/llvm-project/.ci/cache_lit_timing_files.py

## Purpose

This script downloads and uploads `.lit_test_times.txt` files to a Google Cloud Storage bucket so LLVM premerge jobs can reuse lit test timing data. The timing files help lit schedule tests more efficiently and can reduce overall test duration.

## Important APIs/Data Structures

The primary APIs are `upload_timing_files(storage_client, bucket_name)`, `download_timing_files(storage_client, bucket_name)`, `_maybe_upload_timing_file(bucket, timing_file_path)`, and `_maybe_download_timing_file(blob)`. `GCS_PARALLELISM = 100` controls the size of the `multiprocessing.pool.ThreadPool`. Blob names are mapped under the `lit_timing/` prefix while local files keep their relative paths.

## Control Flow

The command-line entry point expects exactly one action: `download` or `upload`. It creates a `google.cloud.storage.Client`, reads `CACHE_GCS_BUCKET`, and dispatches to the requested function. Upload recursively finds `**/.lit_test_times.txt`, creates one asynchronous upload per file, and waits for all futures. Download lists blobs under `lit_timing`, creates local directories as needed, downloads each blob concurrently, and emits GitHub workflow warnings for list or download failures.

## Dependencies

The script uses `google-cloud-storage` and `google.api_core.exceptions`, plus standard `sys`, `os`, `logging`, `multiprocessing.pool`, `pathlib`, and `glob`. It depends on cloud credentials being available in the CI environment and on `CACHE_GCS_BUCKET` naming a readable/writable bucket.

## Integration Points

`.ci/utils.sh` calls `python .ci/cache_lit_timing_files.py download` on GitHub Actions when the runner architecture is not ARM64. Upload is available for post-run cache refresh, although the listed shell scripts only show download. The script integrates with GitHub Actions annotations through `::warning file=cache_lit_timing_files.py::...`.

## Risks

The thread pool parallelism is high, so bucket throttling or local file-system pressure is possible on small machines. Download calls `future.wait()` and checks `successful()` without raising detailed exceptions, which keeps CI moving but can hide individual file failures. Blob paths are stripped with `removeprefix("lit_timing/")`; unexpected blob names under the prefix could create surprising local paths.

## Test/Build Signals

There is no listed unit test. Build signal is operational: CI logs should show `Done downloading` or `Done uploading`, and lit should find `.lit_test_times.txt` files before running tests. Missing or inaccessible buckets are intentionally downgraded to warnings during list failures.
