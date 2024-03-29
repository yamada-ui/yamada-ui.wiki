<p align='center'>
  English | <a href='https://github.com/yamada-ui/yamada-ui/wiki/%E3%83%86%E3%82%B9%E3%83%88%E3%81%AE%E3%81%9F%E3%82%81%E3%81%AE%E3%83%92%E3%83%B3%E3%83%88'>日本語</a>
</p>

This document summaries tips related to testing for Yamada UI.

## How to Run Tests

**To run all tests**

```bash
pnpm test
```

**To run tests for a single component**

```bash
pnpm test <component_name>

# Example for Modal component
pnpm test modal
```

## How to Check Test Coverage

**Local Environment**

1. Execute `pnpm test:ui`
2. Access `http://localhost:51204/__vitest__/`
3. Click on the red frame.
<img width="485" alt="スクリーンショット 2024-03-26 午後6 29 49" src="https://github.com/yamada-ui/yamada-ui/assets/83833293/4c013c01-2ebe-4ecf-a129-973966c8c40c">


**Environment on Main Branch**

Access [Codecov](https://app.codecov.io/gh/yamada-ui/yamada-ui)

## npm scripts for testing

### `test`

Use this when you want to run the tests just once.

### `test:watch`

Use this when you want to re-run tests every time a file change is detected.

### `test:coverage`

Use this when you want to run tests and check coverage.

### `test:ui`

Use this when you want to use the beautiful UI;

![image](https://github.com/yamada-ui/yamada-ui/assets/33865215/ffa72f8a-8484-4217-bc6d-435a549d13ed)


### `test:ci`

This is a command for CI (Continuous Integration). It is rarely used on a local machine during development.

## Frequently Asked Questions

- Should I add tests when making changes?

  - Yes. However, adding tests is not necessary for typo corrections, documentation updates, or code refactoring.

- Is it necessary to run `pnpm changeset` for a PR that only adds tests?

  - No, it is not necessary.

- What is Codecov?
  - In Yamada UI, we use [Codecov](https://about.codecov.io/) to visualize test coverage after creating a PR. If you receive a warning from Codecov, it may indicate that the changes have not been tested. Therefore, it is necessary to either fix the untested changes or add new tests.
