# Research: sources/llvm-project/cross-project-tests/debuginfo-tests/dexter/LICENSE.txt

## Purpose
This file carries the license terms for the Dexter subtree in LLVM. It is not executable code, but it defines the legal boundary for copying, modifying, distributing, and attributing the Dexter sources.

## Important APIs/Data Structures
There are no program APIs. The important structure is the license text itself: Apache License 2.0 with LLVM exception language, including redistribution conditions, patent grant, warranty disclaimer, limitation of liability, and LLVM-specific exception terms.

## Control Flow
No runtime control flow exists. The document is consumed by humans and tooling that checks licensing metadata. Source files in this subset refer to LLVM licensing in their headers and SPDX identifiers, with this file serving as the detailed local license reference.

## Dependencies
It depends conceptually on the Apache 2.0 license and the LLVM exception. It also aligns with SPDX tags used throughout the Python and C files.

## Integration Points
The file integrates with repository compliance processes, source header audits, downstream redistribution, and packaging of the Dexter tool. It explains why files can carry `SPDX-License-Identifier: Apache-2.0 WITH LLVM-exception`.

## Risks
The main risk is accidental divergence between this text and SPDX/header metadata. Any edits here have project-wide legal implications and should not be treated as a normal documentation cleanup.

## Test/Build Signals
There are no build signals. Validation comes from license scanners, SPDX checks, and human review against upstream LLVM license policy.
