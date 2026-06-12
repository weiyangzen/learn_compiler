# Research: sources/linux/drivers/gpu/drm/ci/check-patch.py

## Purpose
This Python script runs `scripts/checkpatch.pl` against the commits in a merge request range and converts selected warnings/errors into a CI failure.

## Important APIs/Data Structures
- `CHECKPATCH_TYPES` is read from the environment and split into the `--types` argument.
- `CI_MERGE_REQUEST_DIFF_BASE_SHA` defines the lower bound for `git log` and checkpatch's `--git` range.
- `subprocess.check_output()` gathers commit logs; `subprocess.run()` invokes checkpatch with captured output.

## Control Flow
The script exits successfully when the merge request log is empty. Otherwise it runs `scripts/checkpatch.pl --git <base>.. --show-types --types <types>`, prints stdout, and exits with checkpatch's return code when nonzero.

## Dependencies
It depends on Python 3, Git metadata for the merge request diff base, the kernel `scripts/checkpatch.pl` script, and the `CHECKPATCH_TYPES` variable supplied by `static-checks.yml`.

## Integration Points
`static-checks.yml` runs this script only for merge request pipelines. It provides style and commit-message validation before build and test stages proceed.

## Risks
The script assumes merge request environment variables are present; outside MR pipelines it may fail unless guarded by CI rules. It only checks the configured type list, so other checkpatch findings are ignored. Empty logs cause an immediate pass, which is correct for empty ranges but could hide a bad base SHA.

## Test/Build Signals
Useful signals are printed checkpatch output, nonzero exit when selected types are found, and a zero exit when no selected issues exist or the MR range is empty.
