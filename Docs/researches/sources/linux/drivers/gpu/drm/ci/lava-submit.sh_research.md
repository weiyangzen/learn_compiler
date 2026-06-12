# Research: sources/linux/drivers/gpu/drm/ci/lava-submit.sh

## Purpose
This script prepares the rootfs, DUT environment file, overlays, and concrete `lava-job-submitter` invocation for DRM CI hardware jobs.

## Important APIs/Data Structures
- `ROOTFS_URL`, `KERNEL_IMAGE_NAME`, `KERNEL_IMAGE_TYPE`, `DTB`, `DEVICE_TYPE`, and `BOOT_METHOD` describe the boot payload.
- `dut-env-vars.sh` is produced by `fdo_filter_env_vars` and gains `SCRIPTS_DIR=$CI_PROJECT_DIR/install` for the DUT.
- `LAVA_EXTRA_OVERLAYS` collects optional firmware overlays plus the `kernel-build` overlay from `${PIPELINE_ARTIFACTS_BASE}/${DEBIAN_ARCH}/kernel-files.tar.zst`.
- `results/lava.log` and `results/lava_job_detail.json` capture submission output and structured details.

## Control Flow
The script sources `FDO_CI_BASH_HELPERS`, resolves `ROOTFS_URL` with `fdo_find_s3_path`, recreates `results/`, writes filtered DUT environment variables, tails `results/lava.log`, builds optional firmware and kernel overlays, and invokes `lava-job-submitter` with farm, device, boot, kernel, DTB, JWT, visibility, tags, and structured-log options.

## Dependencies
It depends on `FDO_CI_BASH_HELPERS`, Mesa CI helper functions such as `fdo_find_s3_path`, `fdo_filter_env_vars`, and section logging, available rootfs/kernel artifacts, optional firmware paths, `lava-job-submitter`, and LAVA variables from `test.yml`.

## Integration Points
`.lava-test` jobs in `test.yml` extract build artifacts and run `./artifacts/lava-submit.sh`. Device-specific jobs set variables consumed here.

## Risks
Failures can come from helper functions, missing rootfs artifacts, missing `kernel-files.tar.zst`, or LAVA submission itself. URL construction depends on S3 variables and kernel artifact naming matching `build.sh`. Optional firmware overlays must match the target device or boot can fail before tests run.

## Test/Build Signals
Signals are `dut-env-vars.sh`, `results/lava.log`, `results/lava_job_detail.json`, a submitted LAVA job, device boot logs, and eventual execution of `HWCI_TEST_SCRIPT` on the DUT.
