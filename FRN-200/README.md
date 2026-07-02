# ⚛️ FRN-200 React/Next.js Task: Enterprise Multi-Step Product Builder

## 📝 Description

Develop a complex multi-step dynamic product customizer/builder utilizing Next.js App Router. This task tests your capabilities in managing complex application state, building highly nested form states, writing custom hooks, and rendering optimizations.

---

## 🛠️ Technical Requirements

### 1. Advanced Next.js (App Router)

- Utilize Next.js App Router architecture efficiently.
- Leverage **Server Components (RSC)** for initial data fetching and **Client Components** exclusively for interactive state mutations.
- Implement parallel or nested dynamic layouts to handle the various steps of the product builder seamlessly.

### 2. Complicated Forms & State Management

- Build a dynamic **Multi-step Form** with conditional validation rules (e.g., choices made in Step 1 dynamically alter options and requirements in Step 2).
- Integrate standard form libraries like **React Hook Form** paired with schema validation such as **Zod**.
- Manage the persistent builder state seamlessly across route changes and refreshes (utilizing React Context, a dedicated State Manager like Zustand, or URL Query Parameters).

### 3. Performance Optimization & Custom Hooks

- Extract abstract core features (e.g., dynamic pricing calculations or step navigation logic) into reusable, decoupled **Custom Hooks**.
- Optimize rendering behavior to guarantee high performance; use `useMemo` and `useCallback` strategically to prevent unnecessary re-renders during high-frequency form typing or component mutations.

### 4. Code Architecture & Testing

- Organize your project files following an production-grade pattern (e.g., clear separation of `/components`, `/hooks`, `/types`, and `/services`).
- Write automated unit or integration tests for your core calculation hooks or form state workflows using **Jest** and **React Testing Library**.

---

## 🎯 Technical Success Criteria (The Ruler)

Your submission will be evaluated based on the following metrics:

- **Clean File Structure:** Highly modular, scannable directory layouts with robust component reusability.
- **State Integrity:** Flawless handling of complicated dynamic form states, ensuring no missing validation edge cases or memory leaks on deep nested schemas.

---

## 🚀 Submission Protocol

1. Push your solution to a **Private/Public Repository** on your personal GitHub account.
2. Include a comprehensive `README.md` stating your architectural strategy, chosen state management, and directions to run the testing suite.
3. Open a **New Issue** in this repository titled: `submission/FRN-200: YourName`.
4. Provide access or link your repository inside the thread to initiate technical code review feedback.
