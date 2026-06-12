# Research: sources/llvm-project/.github/workflows/release-sources.yml

## Purpose
Packages LLVM release source tarballs, generates digests, and optionally uploads/attests them.

## Important APIs/data structures
Jobs are `inputs`, `release-sources`, and `attest-release-sources`; outputs carry ref, version, digest, and artifact ID.

## Control flow
It collects/normalizes inputs, checks out the requested ref, installs dependencies, creates source tarballs, writes sha256 digests, uploads source artifacts, and calls upload-release-artifact for attestation/upload.

## Dependencies
Depends on release source scripts, artifact upload, upload-release-artifact action, and release manager secrets for upload.

## Integration points
Official source package generation for release tasks and manual dispatches.

## Risks
Tarball reproducibility, ref selection, and upload permissions are critical; PR mode must avoid accidental release upload.

## Test/build signals
Tarball artifact, digest output, attestation, and upload status are the signals.
