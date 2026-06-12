# Research: sources/linux/tools/unittests/test_kdoc_parser.py

## Purpose
`test_kdoc_parser.py` tests the Python kernel-doc parser and output generators using both hand-written self-tests and dynamic scenarios from `kdoc-test.yaml`.

## Important APIs/Data Structures
It imports `KdocConfig`, `KdocItem`, `KernelDoc`, `RestFormat`, `ManFormat`, `CTransforms`, and `TestUnits`. Helper classes include `MockLogging`, `MockKdocConfig`, `GenerateKdocItem`, output test classes, and `KernelDocDynamicTests`.

## Control Flow
Helpers normalize whitespace and timestamps. Parser tests mock `open()` to feed inline C source into `KernelDoc.parse_kdoc()`, then compare export tables and `KdocItem` fields. Output tests call formatter classes and compare generated man/rst text. At import time, `KernelDocDynamicTests.create_tests()` reads YAML and attaches unittest methods to the relevant classes.

## Dependencies
It depends on PyYAML, Python unittest/mock, local kernel-doc parser/output modules, and the YAML corpus. Optional CLI parsing is delegated to `TestUnits`.

## Integration Points
This file connects the declarative YAML test format to executable parser and renderer tests. It is the central regression test for kernel-doc parsing behavior in the tools Python library.

## Risks
Dynamic test creation happens at import time, so YAML syntax or schema drift can break module loading. Method names are generated from scenario names and can collide. Whitespace relaxation can hide formatting regressions in some paths while strict man output still checks normalized timestamps.

## Test/Build Signals
Run directly or through `run.py`. The `-y/--yaml-file` option allows alternate YAML corpora for focused validation.
