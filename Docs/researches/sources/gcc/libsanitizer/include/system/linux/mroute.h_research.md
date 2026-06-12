# Research: sources/gcc/libsanitizer/include/system/linux/mroute.h

## Purpose
This wrapper works around an old `<linux/mroute.h>` inclusion bug that pulled in kernel networking headers which conflicted with userspace headers.

## Important APIs/data structures
- It checks `LINUX_VERSION_CODE`.
- For header versions before 2.6.26, it defines `_LINUX_IN_H` and includes `<linux/types.h>` to prevent the problematic `<linux/in.h>` inclusion path.
- It then forwards to `#include_next <linux/mroute.h>`.

## Control flow
Preprocessor gating is the entire control flow. Old headers take the workaround path; newer headers directly include the native multicast routing header.

## Dependencies
It depends on `<linux/version.h>`, `<linux/types.h>` for the workaround branch, and the system `<linux/mroute.h>` implementation.

## Integration points
This file integrates with any sanitizer code that needs kernel multicast-routing declarations but must remain buildable with historical header sets.

## Risks
The workaround intentionally suppresses a kernel-header include path, so it relies on the remaining type coverage being sufficient. If a platform vendor backported partial fixes, version checks could misclassify behavior.

## Test/build signals
Its primary signal is build success in the presence of old Linux headers with userspace conflicts. The comment documents the specific historical incompatibility, which is valuable maintenance context.
