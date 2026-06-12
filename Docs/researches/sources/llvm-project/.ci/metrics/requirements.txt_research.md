# Research: sources/llvm-project/.ci/metrics/requirements.txt

## Purpose

This is the minimal direct dependency input for the `.ci/metrics` Python environment.

## Important APIs/Data Structures

The file contains two exact direct pins: `pygithub==2.5.0` for GitHub API access and `python-dateutil==2.9.0.post0` for date/time support used by PyGithub or related tooling.

## Control Flow

There is no runtime control flow. The file is consumed by dependency tooling such as `pip-compile` to produce `requirements.lock.txt`, and can also be installed directly in less strict environments.

## Dependencies

Direct dependencies are PyGithub and python-dateutil. Transitive dependencies are represented in `requirements.lock.txt`, including requests, cryptography, PyNaCl, urllib3, and certifi.

## Integration Points

This file is the source requirement manifest for `metrics.py`. The lock-file header records it as the input to `pip-compile --generate-hashes --output-file=./requirements.lock.txt ./requirements.txt`.

## Risks

Exact pins in this input make upgrades explicit but can lag behind package security fixes or API improvements. Installing this file directly lacks the transitive hash guarantees of `requirements.lock.txt`.

## Test/Build Signals

Regenerating `requirements.lock.txt` from this file should preserve a coherent dependency graph. Running `metrics_test.py` after installation validates the dependencies needed for local metrics behavior.
